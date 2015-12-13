# The values of p<sub>1</sub> and p<sub>2</sub> for various datasets
## Two random landmarks
|dataset|un-normalized|normalized|
|---|---|---|
|glove.840B.300d|0.859/0.848|0.783/0.633|
|glove.twitter.27B.200d|0.850/0.829|0.722/0.555|
|MNIST|0.908/0.624|0.904/0.587|
## Centered Hyperplanes
|dataset|un-normalized|normalized|
|---|---|---|
|MNIST||0.810/0.500|
## Random projections
|dataset|un-normalized|normalized|
|---|---|---|
|glove.840B.300d|0.646/0.5|0.694/0.5|
|glove.twitter.27B.200d|0.642/0.5|0.673/0.5|
## First PCA direction
|dataset|un-normalized|normalized|
|---|---|---|
|glove.840B.300d|/0.5|/0.5|
|glove.twitter.27B.200d|/0.5|/0.5|
## 2-Means
|dataset|un-normalized|normalized|
|---|---|---|
|glove.840B.300d|/|/|
|glove.twitter.27B.200d|/|/|

# Tree of cross-polytopes
* Dataset: glove.840B.300d
* Without re-centering:
  * 762851 non-empty bins
  * sum of squares of sizes: 16860184
  * top 20 bins:
3634
3302
2880
2595
2314
1944
1564
1420
1310
981
885
866
714
648
641
641
633
618
613
604
* With re-centering:
  * 866497 non-empty bins
  * sum of squares of sizes: 4422522
  * top 20 bins: 306
260
233
232
227
163
155
141
133
132
131
131
125
124
123
118
118
117
115
115

* 10 tables:
 * 22873 probes
 * average total query time: 0.0286515
 * average lsh time: 0.00243888
 * average hash table time: 0.0055679
 * average distance time: 0.0157053
 * average number of candidates: 108373
 * average number of unique candidates: 97005.1
* 70 tables:
 * 10336 probes
 * average total query time: 0.0178423
 * average lsh time: 0.00346858
 * average hash table time: 0.00305082
 * average distance time: 0.00882701
 * average number of candidates: 73554.4
 * average number of unique candidates: 51509.7

