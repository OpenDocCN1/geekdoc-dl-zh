
然后，我们初始化 dlib 关联`tracker`，并开始跟踪由我们的对象检测器找到的`rect`ROI（**行 169-171**）。第 175 行将`tracker`添加到我们的`trackers`列表中。

现在让我们来处理事件，我们将执行**对象跟踪**而不是对象检测：

```py
    # otherwise, we should utilize our object *trackers* rather than
    # object *detectors* to obtain a higher frame processing
    # throughput
    else:
        # loop over the trackers
        for tracker in trackers:
            # update the tracker and grab the updated position
            tracker.update(rgb)
            pos = tracker.get_position()

            # unpack the position object
            startX = int(pos.left())
            startY = int(pos.top())
            endX = int(pos.right())
            endY = int(pos.bottom())

            # add the bounding box coordinates to the rectangles list
            rects.append((startX, startY, endX, endY))

    # use the centroid tracker to associate the (1) old object
    # centroids with (2) the newly computed object centroids
    objects = ct.update(rects)
```

对象跟踪在我们的 RPi 上的计算量较小，所以大多数时候（即除了每隔 *N* `"track_object"`帧）我们将执行*跟踪*。

**第 180-185 行**循环显示可用的`trackers`和`update`每个对象的位置。

**第 188-194 行**将对象的边界框坐标添加到`rects`列表。

**行 198** 然后使用物体*检测*或物体*跟踪* `rects`来更新`CentroidTracker`的`objects`。

现在让我们循环一遍`objects`，并逐步计算速度：

```py
    # loop over the tracked objects
    for (objectID, centroid) in objects.items():
        # check to see if a trackable object exists for the current
        # object ID
        to = trackableObjects.get(objectID, None)

        # if there is no existing trackable object, create one
        if to is None:
            to = TrackableObject(objectID, centroid)
```

每个可跟踪对象都有一个关联的`objectID`。**第 204-208 行**如有必要，创建一个可跟踪对象（带 ID）。

从这里，我们将检查是否已经估计了这个可跟踪对象的速度：

```py
        # otherwise, if there is a trackable object and its speed has
        # not yet been estimated then estimate it
        elif not to.estimated:
            # check if the direction of the object has been set, if
            # not, calculate it, and set it
            if to.direction is None:
                y = [c[0] for c in to.centroids]
                direction = centroid[0] - np.mean(y)
                to.direction = direction
```

如果还没有估计出速度（**行 212**），那么我们首先需要确定物体运动的`direction`（**行 215-218**）。

正值表示从左向右移动，负值表示从右向左移动。

知道方向是很重要的，这样我们就可以正确估计两点之间的速度。

有了`direction`，现在让我们收集我们的时间戳：

```py
            # if the direction is positive (indicating the object
            # is moving from left to right)
            if to.direction > 0:
                # check to see if timestamp has been noted for
                # point A
                if to.timestamp["A"] == 0 :
                    # if the centroid's x-coordinate is greater than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] > conf["speed_estimation_zone"]["A"]:
                        to.timestamp["A"] = ts
                        to.position["A"] = centroid[0]

                # check to see if timestamp has been noted for
                # point B
                elif to.timestamp["B"] == 0:
                    # if the centroid's x-coordinate is greater than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] > conf["speed_estimation_zone"]["B"]:
                        to.timestamp["B"] = ts
                        to.position["B"] = centroid[0]

                # check to see if timestamp has been noted for
                # point C
                elif to.timestamp["C"] == 0:
                    # if the centroid's x-coordinate is greater than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] > conf["speed_estimation_zone"]["C"]:
                        to.timestamp["C"] = ts
                        to.position["C"] = centroid[0]

                # check to see if timestamp has been noted for
                # point D
                elif to.timestamp["D"] == 0:
                    # if the centroid's x-coordinate is greater than
                    # the corresponding point then set the timestamp
                    # as current timestamp, set the position as the
                    # centroid's x-coordinate, and set the last point
                    # flag as True
                    if centroid[0] > conf["speed_estimation_zone"]["D"]:
                        to.timestamp["D"] = ts
                        to.position["D"] = centroid[0]
                        to.lastPoint = True
```

**第 222-267 行**为我们的每一列 *A、B、C、*和 *D* 收集从**从左到右**移动的汽车的时间戳。

让我们检查列 *A* 的计算：

1. 第 225 行检查是否为点 *A* 制作了时间戳，如果没有，我们将继续这样做。
2. **行 230** 检查当前 *x* 坐标`centroid`是否大于列 *A*。
3. 如果是这样，**行 231 和 232** 记录了一个时间戳和`centroid`的确切的*x*–`position`。
4. 列 *B、C、*和 *D* 使用相同的方法收集时间戳和位置，只有一个例外。对于 *D* 列，`lastPoint`标记为`True`。我们稍后将使用此标志来表示是时候执行速度公式计算了。

现在让我们对**从右到左**行驶的汽车（即`direction < 0`）执行相同的时间戳、位置和最后点更新：

```py
            # if the direction is negative (indicating the object
            # is moving from right to left)
            elif to.direction < 0:
                # check to see if timestamp has been noted for
                # point D
                if to.timestamp["D"] == 0 :
                    # if the centroid's x-coordinate is lesser than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] < conf["speed_estimation_zone"]["D"]:
                        to.timestamp["D"] = ts
                        to.position["D"] = centroid[0]

                # check to see if timestamp has been noted for
                # point C
                elif to.timestamp["C"] == 0:
                    # if the centroid's x-coordinate is lesser than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] < conf["speed_estimation_zone"]["C"]:
                        to.timestamp["C"] = ts
                        to.position["C"] = centroid[0]

                # check to see if timestamp has been noted for
                # point B
                elif to.timestamp["B"] == 0:
                    # if the centroid's x-coordinate is lesser than
                    # the corresponding point then set the timestamp
                    # as current timestamp and set the position as the
                    # centroid's x-coordinate
                    if centroid[0] < conf["speed_estimation_zone"]["B"]:
                        to.timestamp["B"] = ts
                        to.position["B"] = centroid[0]

                # check to see if timestamp has been noted for
                # point A
                elif to.timestamp["A"] == 0:
                    # if the centroid's x-coordinate is lesser than
                    # the corresponding point then set the timestamp
                    # as current timestamp, set the position as the
                    # centroid's x-coordinate, and set the last point
                    # flag as True
                    if centroid[0] < conf["speed_estimation_zone"]["A"]:
                        to.timestamp["A"] = ts
                        to.position["A"] = centroid[0]
                        to.lastPoint = True
```

**第 271-316 行**在汽车经过列 *D、C、B、*和 *A* 时获取它们的时间戳和位置（同样，用于**从右到左**跟踪）。对于 *A* 来说`lastPoint`被标记为`True`。

现在汽车的`lastPoint`是`True`，我们可以计算速度：
