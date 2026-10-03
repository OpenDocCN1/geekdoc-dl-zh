
## 下一章

下一章我们将学习关于池化层

# 加速运算

## 介绍

在本章中，我们展示了一种将卷积操作转换为矩阵乘法的方法。这样做的优点是计算速度更快，但内存使用更多。我们使用`im2col`操作，该操作将输入图像或批处理转换为矩阵，然后将此矩阵与我们的核的重新形状版本相乘。然后，在最后，我们将这个乘积矩阵重新形状回图像，使用`col2im`操作。

## Im2col

如前面的源代码所示，我们使用了许多 for 循环来实现卷积，虽然这对学习很有用，但速度不够快。在本节中，我们将学习如何以矢量化的方式实现卷积。

首先，如果我们仔细检查卷积的代码，基本上是核滤波器与移动窗口选择的局部区域之间的点积，该窗口对与我们的核相同大小的补丁进行采样。

如果我们将所有可能的窗口展开到内存中并将点积作为矩阵乘法执行，会发生什么。答案是 200 倍或更多的加速，但会增加更多的内存消耗。

例如，如果输入是 [227x227x3] 并且要用 11x11x3 的滤波器进行步幅 4 和填充 0 的卷积，则会从输入中取 [11x11x3] 的像素块，并将每个块拉伸成大小为 363 的列向量。

使用输入 227、步幅 4 和填充 0 进行计算，得到 ((227-11)/4)+1 = 55 的宽度和高度的位置，导致输出矩阵 `X_col` 的大小为 [363 x 3025]。

这里的每一列都是一个拉伸的感受野（深度补丁），总共有 55*55 = 3025 个。

总结我们如何计算 `im2col` 输出大小：

```
[img_height, img_width, img_channels] = size(img);
newImgHeight = floor(((img_height + 2*P - ksize) / S)+1);
newImgWidth = floor(((img_width + 2*P - ksize) / S)+1);        
cols = single(zeros((img_channels*ksize*ksize),(newImgHeight * newImgWidth))); 
```

CONV 层的权重也被拉伸成行。例如，如果有 96 个大小为 [11x11x3] 的滤波器，这将给出一个大小为 [96 x 363] 的矩阵 `W_row`，其中 11x11x3=363。

图像和核被转换后，卷积可以实现为简单的矩阵乘法，在我们的情况下，它将是 `W_col[96 x 363]` 乘以 `X_col[363 x 3025]` 的矩阵乘法，结果为一个矩阵 [96 x 3025]，需要重新调整形状为 [55x55x96]。

最终的重塑也可以实现为一个名为 `col2im` 的函数。

请注意，一些 `im2col` 的实现可能会得到转置的结果，如果是这种情况，则必须改变矩阵乘法的顺序。

### 正向传播图

为了帮助 `im2col` 与卷积的使用，并推导出反向传播，让我们将 `im2col` 的卷积显示为一个图。这里的输入张量是一个 3 通道 4x4 图像。它将传递到一个具有 S:1 P:0 K:2 和 F:1（输出体积）的卷积层。

### 反向传播图

使用 `im2col` 技术的计算图类似于具有相同格式的 FC 层，不同之处在于现在我们有一堆重塑、转置和 `im2col` 块。

关于反向传播过程中的重塑和转置，你只需反转它们的操作，再次使用另一个重塑或转置即可，唯一要记住的重要事情是，如果你在正向传播中使用了行主重塑，则在反向传播中需要使用行主重塑。

唯一需要注意的是 `im2col` 反向传播操作。问题在于它不能被实现为简单的重塑。这是因为补丁实际上可能会重叠（取决于步幅），因此你需要在补丁相交的地方求梯度的总和。

### Matlab 正向传播

```
function [activations] = ForwardPropagation(obj, input, weights, bias)
    % Tensor format (rows,cols,channels, batch) on matlab
    [H,W,~,N] = size(input);
    [HH,WW,C,F] = size(weights);

    % Calculate output sizes
    H_prime = (H+2*obj.m_padding-HH)/obj.m_stride +1;
    W_prime = (W+2*obj.m_padding-WW)/obj.m_stride +1;

    % Alocate memory for output
    activations = zeros([H_prime,W_prime,F,N]);

    % Preparing filter weights
    filter_col = reshape(weights,[HH*WW*C F]);
    filter_col_T = filter_col';

    % Preparing bias
    if ~isempty(bias)
        bias_m = repmat(bias,[1 H_prime*W_prime]);
    else
        b = zeros(size(filter_col,1),1);
        bias_m = repmat(b,[1 H_prime*W_prime]);
    end

    % Here we convolve each image on the batch in a for-loop, but the im2col
    % could also handle a image batch at the input, so all computations would
    % be just one big matrix multiplication. We opted now for this to test the
    % par-for implementation with OpenMP on CPU
    for idxBatch = 1:N
        im = input(:,:,:,idxBatch);    
        im_col = im2col_ref(im,HH,WW,obj.m_stride,obj.m_padding,1);
        mul = (filter_col_T * im_col) + bias_m;
        activations(:,:,:,idxBatch) =  reshape_row_major(mul,[H_prime W_prime size(mul,1)]);                                                
    end

    % Cache results for backpropagation
    obj.activations = activations;
    obj.weights = weights;
    obj.biases = bias;
    obj.previousInput = input;            
end 
```

### Matlab 反向传播

```
function [gradient] = BackwardPropagation(obj, dout)
    dout = dout.input;  
    [H,W,~,N] = size(obj.previousInput);
    [HH,WW,C,F] = size(obj.weights);  

    % Calculate output sizes
    H_prime = (H+2*obj.m_padding-HH)/obj.m_stride +1;
    W_prime = (W+2*obj.m_padding-WW)/obj.m_stride +1;

    % Preparing filter weights 
    filter_col_T = reshape_row_major(obj.weights,[F HH*WW*C]);                                                

    % Initialize gradients
    dw = zeros(size(obj.weights));
    dx = zeros(size(obj.previousInput));            
    % Get the bias gradient which will be the sum of dout over the
    % dimensions (batches(4), rows(1), cols(2))
    db = sum(sum(sum(dout, 1), 2), 4);

    for idxBatch = 1:N
        im = obj.previousInput(:,:,:,idxBatch);    
        im_col = im2col_ref(im,HH,WW,obj.m_stride,obj.m_padding,1);
        dout_i = dout(:,:,:,idxBatch);

        dout_i_reshaped = reshape_row_major(dout_i,[F, H*W]);                

        dw_before_reshape = dout_i_reshaped * im_col';                
        dw_i = reshape(dw_before_reshape',[HH, WW, C, F]);
        dw = dw + dw_i;

        % We now have the gradient just before the im2col
        grad_before_im2col = (dout_i_reshaped' * filter_col_T);                
        % Now we need to backpropagate im2col (im2col_back),
        % results will padded by one always
        dx_padded = im2col_back_ref(grad_before_im2col,H_prime, W_prime, obj.m_stride, HH, WW, C);                
        % Now we need to take out the pading
        dx(:,:,:,idxBatch) = dx_padded(2:end-1, 2:end-1,:);
    end

    %% Output gradients 
    gradient.bias = db;
    gradient.input = dx;  
    gradient.weight = dw;

end 
```

### Matlab im2col

```
function [ img_matrix ] = im2col_ref( inputImg, k_height, k_width, S , P, isConv )
%IM2COL Convert image to a matrix, this step is used to accelerate
%convolutions, implementing the convolution as a matrix multiplication
% This version currently does not support batch of images, we choose this
% because we're first going to use the CPU mode, and we want to relly on
% parfor (OpenMP)
coder.extrinsic('warning')
% Get Image dimensions
[imgHeight, imgWidth, imgChannels] = size(inputImg);

% Calculate convolved result size.
newImgHeight = ((imgHeight + 2*P - k_height) / S)+1;
newImgWidth = ((imgWidth + 2*P - k_width) / S)+1;
offset_K_Height = 0;
offset_K_Width = 0;

% Check if it is a real number
if rem(newImgHeight,1) ~= 0 || rem(newImgWidth,1) ~= 0
    warning('warning: Invalid stride or pad for input\n');
    if isConv
        % Convolution do a floor
        newImgHeight = floor(((imgHeight + 2*P - k_height) / S)+1);
        newImgWidth = floor(((imgWidth + 2*P - k_width) / S)+1);        
    else
        % Pooling do a ceil and adapt the sampling window
        newImgHeight = ceil(((imgHeight + 2*P - k_height) / S)+1);
        newImgWidth = ceil(((imgWidth + 2*P - k_width) / S)+1);
        offset_K_Height = k_height - 1;
        offset_K_Width = k_width - 1;
    end
end

% Allocate output sizes
img_matrix = zeros(...
    (imgChannels*k_height*k_width),(newImgHeight * newImgWidth) ...
    );

% Only pad if needed
if P ~= 0
    inputImg_Padded = padarray(inputImg,[P P]);
    % Get dimensions again before iterate on padded image, otherwise we will
    % keep sampling with the old (unpadded size)
    [imgHeight, imgWidth, ~] = size(inputImg_Padded);
end

% Iterate on the input image like a convolution
cont = 1;
for r=1:S:(imgHeight-offset_K_Height)
    for c=1:S:(imgWidth-offset_K_Width)
        % Avoid slide out of the image (Security buffer overflow)
        if (((c+k_width)-1) <= imgWidth) && (((r+k_height)-1) <= imgHeight)
            % Select window on input volume
            if P == 0
                patch = inputImg(r:(r+k_height)-1,c:(c+k_width)-1,:);
            else
                patch = inputImg_Padded(r:(r+k_height)-1,c:(c+k_width)-1,:);
            end

            % Convert patch to a col vector, the matlab reshape order is
            % row major while other languages (C/C++, python) are col
            % major, on this particular case (im2col, then matrix mult with
            % the kernel) this order will not mather, but it's not allways
            % true...
            patchRow = reshape(patch,[],1);

            % Append the transformed patch into the output matrix
            img_matrix(:,cont) = patchRow;
            cont = cont+1;
        end
    end
end

end 
```

### Matlab im2col 反向传播
