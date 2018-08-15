# Polygonizer::polygonize()
> https://github.com/libgeos/geos

## 1. 删除度为1的边

```cpp
        graph->deleteDangles(dangles);
```

## 2. 删除割边

```cpp
	graph->deleteCutEdges(cutEdges);
```