example for the logic of counting different elements in a numpy array

```python
listinha = np.array([[1],[2],[2],[3],[3],[3],[4],[4],[4],[4]])
e_c = list(set(listinha[:,0]))
p = []
for j in e_c:
  p.append(listinha.tolist().count(j)/np.shape(listinha[:,0])[0])
p
```

you can also run: ```mtxslv_entropy(listinha)```. The result must be _1.2798542258336676_.


Dataset for testing ```best_classifier_attribute()```:
```python
listinha_2 = np.concatenate((listinha,listinha),axis = 1)
labels_2 = np.array([[0],[0],[0],[0],[0],[1],[1],[1],[1],[1]])
```