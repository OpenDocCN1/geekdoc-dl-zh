
在进行了必要的修改以支持多输出后，`MLP.py`脚本列在下面的代码块中。

```
def backward_pass(x, y, w, net_arch, sop_activ_mul, prediction, learning_rate):
    g1 = MLP.error_predicted_deriv(prediction, y)
    
    g2 = MLP.sigmoid_sop_deriv(sop_activ_mul[-1][0])
    
    output_layer_derivs = g2 * g1
    
    layer_weights_derivs = []
    layer_weights_grads = []
    
    if net_arch.shape[0] == 2:
        layer_weights_derivs = [MLP.sop_w_deriv(sop_activ_mul[-1][1])] + layer_weights_derivs
        layer_weights_grads = [layer_weights_derivs[0] * output_layer_derivs] + layer_weights_grads
    
    #     w[-1] = w[-1] - layer_weights_grads[0][0] * learning_rate
    # for out_neuron_idx in range(y.shape[0]):
    #     w[-1][out_neuron_idx] = w[-1][out_neuron_idx] - layer_weights_grads[0][out_neuron_idx] * learning_rate
    
    MLP.trained_ann["derivative_chain"] = output_layer_derivs
    MLP.trained_ann["weights_derivatives"] = layer_weights_derivs
    MLP.trained_ann["weights_gradients"] = layer_weights_grads
    
    return w
    
    w_old = w
    
    # layer_weights_derivs = [MLP.sop_w_deriv(sop_activ_mul[-2][1])] + layer_weights_derivs
    layer_weights_derivs = [MLP.sop_w_deriv(sop_activ_mul[-1][1])] + layer_weights_derivs
    
    layer_weights_grads = [layer_weights_derivs[0] * output_layer_derivs] + layer_weights_grads
    
    # w[-1] = w[-1] - layer_weights_grads[0][0] * learning_rate
    for out_neuron_idx in range(y.shape[0]):
        w[-1][out_neuron_idx] = w[-1][out_neuron_idx] - layer_weights_grads[0][out_neuron_idx] * learning_rate
    
    SOPs_ACTIVs_deriv_individual = []
    deriv_chain_final = []
    
    SOPs_ACTIVs_deriv_individual.append(output_layer_derivs)
    deriv_chain_final.append(output_layer_derivs)
    
    curr_idx = -1
    for curr_lay_idx in range(len(w)-2, -1, -1):
        SOPs_deriv = MLP.sop_w_deriv(w_old[curr_lay_idx + 1])
        ACTIVs_deriv = MLP.sigmoid_sop_deriv(sop_activ_mul[curr_lay_idx][0])
    
        temp = []
        for curr_neuron_idx in range(net_arch[curr_idx]):
            temp.append(ACTIVs_deriv * SOPs_deriv[curr_neuron_idx])
        curr_idx = curr_idx - 1
        temp = numpy.array(temp)
        SOPs_ACTIVs_deriv_individual = [temp] + SOPs_ACTIVs_deriv_individual
    
        temp2 = MLP.deriv_chain_prod(temp[0], deriv_chain_final[-1])
        for neuron_calc_derivs_idx in range(1, temp.shape[0]):
            temp2 = temp2 + MLP.deriv_chain_prod(temp[neuron_calc_derivs_idx], deriv_chain_final[-1])
        deriv_chain_final.append(temp2)
    
        if curr_lay_idx == 0:
            layer_weights_derivs = [MLP.sop_w_deriv(x)] + layer_weights_derivs
        else:
            layer_weights_derivs = [MLP.sop_w_deriv(sop_activ_mul[curr_lay_idx - 1][1])] + layer_weights_derivs
        layer_weights_grads = [layer_weights_derivs[0]] + layer_weights_grads
    
    deriv_chain_final = numpy.array(deriv_chain_final)
    layer_weights_derivs = numpy.array(layer_weights_derivs)
    layer_weights_grads = numpy.array(layer_weights_grads)
    
    deriv_chain_final = numpy.flip(deriv_chain_final)
    
    MLP.trained_ann["derivative_chain"] = deriv_chain_final
    MLP.trained_ann["weights_derivatives"] = layer_weights_derivs
    MLP.trained_ann["weights_gradients"] = layer_weights_grads
    
    for layer_idx in range(len(w) - 1):
        w[layer_idx] = MLP.update_weights(w[layer_idx], layer_weights_grads[layer_idx], deriv_chain_final[layer_idx], learning_rate)
    return w
```
