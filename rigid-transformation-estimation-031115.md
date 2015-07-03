#### Rigid transformation estimation for FOXEL photogrammetric results certification

<br />

<b>Nils Hamel - FOXEL</b> <br />
Mathematician developer <br />
Department of Research and Development

<br />

## Introduction

<p align="justify">
This research goes toward FOXEL photogrammetric metric results certification through well-established land register data in order to determine a robust certification procedure for metric and geo-referenced results. This research focus on rigid transformation estimation to bring photogrammetric metric results on the Swiss Reference System <i>CH1903+</i> that are <i>MN95</i> [1] for planimetry and <i>NF02</i> for altimetry in order to induce a first step toward measures certification. Considering results obtained in Geneva city, the considered reference is <a href="http://ge.ch/sitg/"><i>SITG</i></a> landmark register, <i>SITG</i> being the infrastructure involved in the <a href="http://ge.ch/sitg/services/services-carto/open-data"><i>Open Data</i></a> movement with Geneva State official measurement service as partner.
</p>

## Rigid transformation

<p align="justify">
The problem context is metric sets of points obtained using FOXEL photogrammetry solutions that have to be aligned in specific geographic coordinates systems, <i>CH1903+</i> in our study. In other words, photogrammetric results matches the reference only throught linear transformation (<b>R</b>,<b>t</b>) that we want an estimation to realize alignment. In this specific case, the alignment strategy follows two simple steps that are scale factor and linear transformation estimation.
</p>

<p align="justify">
The alignment parameters estimation is based on <i>n</i> &ge; <i>3</i> selected and ideally identical points in both <i>R</i><sup>3</sup> subsets that are the considered reference <i>F</i> and photogrammetric results <i>P</i> : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**f**<sub>i</sub> &#8712; F &#8834; R<sup>3</sup> and **p**<sub>i</sub> &#8712; P &#8834; R<sup>3</sup>, i = 1, &hellip;, n

<p align="justify">
In other words, a point matching is established between the considered reference and the photogrammetric results in order to have the following spatial relation : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | **f**<sub>i</sub> - **R** **p**<sub>i</sub> + **t** | < &epsilon;<sub>i</sub> &forall; i = 1, &hellip;, n

<p align="justify">
where <i>&epsilon;<sub>i</sub></i> are small non-zero values due to points sampling imprecision.
</p>

#### Scale factor estimation

<p align="justify">
Because photogrammetric results are metric, scaling should not be necessary for <i>MN95</i>/<i>NF02</i> alignement. Moreover, scaling should not be formally considered as part of a rigid transformation. For research and certification purpose, scaling is considered.
</p>

<p align="justify">
The <i>F</i> and <i>P</i> sets being <i>R</i><sup>3</sup> subsets of points with an near-equality relation between them throught a rotation matrix and a translation vector, the scale factor that appears between the reference and the photogrammetry results can be easily computed as follows : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;s = 2(n(n+1))<sup>-1</sup> &sum;<sub>i=1,&hellip;,n,j=i+1,&hellip;,n</sub> | **f**<sub>i</sub> - **f**<sub>j</sub> | | **p**<sub>i</sub> - **p**<sub>j</sub> |<sup>-1</sup>

<p align="justify">
The set of points induced by photogrammetric results is then simply multiplied by the computed scale factor.
</p>

#### Linear transformation estimation

<p align="justify">
With <i>F</i> and <i>P</i> and their relation, the linear transformation consists simply to determine a translation vector <b>t</b> and a rotation matrix <b>R</b> that brings the photogrammetric result on the considered reference. This estimation is computed using the well-known least-squares method through singular value decomposition [2] [3].
</p>

<p align="justify">
We first start by computing the geometrical center, (centroids), of both sets of points <i>F</i> and <i>P</i> as follows : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**c**<sub>&alpha;</sub><sup>j</sup> = n<sup>-1</sup> &sum;<sub>i=1,&hellip;,n</sub>**&alpha;**<sub>i</sub><sup>j</sup> &nbsp; &forall; j = 1,&hellip;,n

<p align="justify">
where <i>&alpha;</i> is related to <i>F</i> and <i>P</i>. Considering the following matrix : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Q** = &sum;<sub>i=1,&hellip;,n</sub> (**p**<sub>i</sub> - **c**<sub>P</sub>)(**f**<sub>i</sub> - **c**<sub>F</sub>)<sup>t</sup>

<p align="justify">
the estimated rotation matrix is simply given by : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**R** = **V** **U**<sup>t</sup>

<p align="justify">
where <b>U</b> and <b>V</b> verify : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Q** = **U** **S** **V**<sup>t</sup>

<p align="justify">
where <b>S</b> is the singular values diagonal matrix. Because we estimates <b>R</b> and <b>t</b> that minimize : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&sum;<sub>i=1,&hellip;,n</sub> | **f**<sub>i</sub> - **R** **p**<sub>i</sub> + **t** |<sup>2</sup>

<p align="justify">
it simply follows that the translation vector is given by : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**t**<sup>j</sup> = **c**<sub>F</sub><sup>j</sup> - **R** **c**<sub>P</sub><sup>j</sup> &nbsp; &forall; j = 1, &hellip;, 3

<p align="justify">
To determine a robust linear transformation estimation, the near-equality relation between <i>F</i> and <i>P</i> has to be sufficiently good (<i>&epsilon;<sub>i</sub></i> as small as possible) and the number of matches has to verify <i>n > 3</i> in order to take advantage of statistical diminution of errors on points sampling.
</p>

## Application and results

<p align="justify">
Two photogrammetric results are considered here to illustrate the rigid transformation estimation for alignment in the <i>CH1903+</i> Swiss Reference System. Both results are induced by digitization campains in Geneva. The considered source and reference is then the official State land register <i>SITG</i>. 
</p>

<p align="justify">
This study focusing on alignment and certification, the rigid transformation estimation application is splitted in two steps : the proper photogrammetric results alignment and the comparison with the reference. The alignment is based on planimetric and altimetric points of <i>SITG</i> land register <i>GeoCadastre</i> map extracted in March <i>2015</i>. The reference used for qualitative certification is based on <i>SITG LIDAR-MNS</i> points sets also extracted in the same time.
</p>

#### Tour-de-Boël street

<p align="justify">
This example considers a small and narrow street which is a typical complicated case for land registering because of its context that does not allow GPS signal and prohibits aerial photography and lidar. The FOXEL ground-based photogrammetric solutions are used to compute the digitization of the street by making a simple round trip corresponding to roughly one hundred camera captures. The following infography illustrates the photogrammetric results alignment compared to the <i>SITG LIDAR-MNS</i> reference : 
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/tour-de-boel-FOXEL-SITG.png">
<img src="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images//tour-de-boel-FOXEL-SITG.png?raw=true" width="512"> <br />
<i>Full resolution image</i>
</a> <br />
<i>FOXEL photogrammetric points set (colored) aligned in CH1903+ MN95/NF02 coordinates system overimposed with LIDAR-MNS points set (gray) on the basis of data from Système d'information du territoire à Genève (SITG), extracted in March 2015</i> <br />
<i>Infography composed with <a href="http://www.danielgm.net/cc/">CloudCompare</a> software</i>
</p>

<p align="justify">
Considering that the street digitization was performed before meeting <i>SITG</i> and having a good comprehension of land register points usable for alignment, leading us to choose less precisely defined points, the qualitative comparison obtined through lidar reference is surprisingly good. Because aerial lidar naturally focus more on roads and roofs, deeper certification of our results is difficult in this early case.
</p>

<p align="justify">
Because our photogrammetric results of this street digitization are dense enough, it is possible to compute a very first orthophotography of this street based only on the obtained points set. After a simple range filtering on points height for roofs component removal, a simple algorithm for missing pixels is applied on the planimetric projection of the points set. As reference, we consider the following <i>SITG</i> orthophotography : 
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/orthophoto-SITG-scale-balance.jpg">
<img src="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/orthophoto-SITG-scale-balance.jpg?raw=true" width="386"> <br />
<i>Full resolution image</i>
</a> <br />
<i>Tour-de-Boël street orthophotography from Système d'information du territoire à Genève (SITG), extracted in March 2015</i>
</p>

<p align="justify">
The previous <i>SITG</i> orthophotography is scaled in order to precisely match the definition of <i>40</i> pixels per meters of the following orthophotography computed using aligned FOXEL photogrammetric points set, both image having the exact same <i>MN95</i> planimetric boundary values : 
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/orthophoto-FOXEL-balance-interpolated.png">
<img src="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/orthophoto-FOXEL-balance-interpolated.png?raw=true" width="386"> <br />
<i>Full resolution image</i>
</a> <br />
<i>Tour-de-Boël street orthophotography computed on the basis of CH1903+ aligned FOXEL photogrammetric points set</i>
</p>

<p align="justify">
This very early orthophotography computed on FOXEL photogrammetric results illustrates how the urban canyon challenge can be solved throught ground-based digitization technology.
</p>

#### Bastions park

<p align="justify">
The second case we consider focus on the <i>International Monument to the Reformation</i> in the <i>Bastions park</i> in Geneva. This monument consists in a vertical wall with statues by the wall. Because of its verticality, the monument and the wall texture is difficult to digitize using aerial photography and lidar. The following image shows the alignment of photogrammetric results compared to <i>SITG LIDAR-MNS</i> reference from a general point of view : 
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/bastions-1-FOXEL-SITG.png">
<img src="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/bastions-1-FOXEL-SITG.png?raw=true" width="512"> <br />
<i>Full resolution image</i>
</a> <br />
<i>FOXEL photogrammetric points set (colored) aligned in CH1903+ MN95/NF02 coordinates system overimposed with LIDAR-MNS points set (gray) on the basis of data from Système d'information du territoire à Genève (SITG), extracted in March 2015</i> <br />
<i>Infography composed with <a href="http://www.danielgm.net/cc/">CloudCompare</a> software</i>
</p>

<p align="justify">
The following second image shows the same alignment results from a point of view closer to the monument wall : 
</p>

<p align="center">
<a href="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/bastions-2-FOXEL-SITG.png">
<img src="https://raw.githubusercontent.com/FOXEL-Labs/Laboratory-of-Geodesy/master/pubs/rigid-transformation-estimation-031115/images/bastions-2-FOXEL-SITG.png?raw=true" width="512"> <br />
<i>Full resolution image</i>
</a> <br />
<i>FOXEL photogrammetric points set (colored) aligned in CH1903+ MN95/NF02 coordinates system overimposed with LIDAR-MNS points set (gray) on the basis of data from Système d'information du territoire à Genève (SITG), extracted in March 2015</i> <br />
<i>Infography composed with <a href="http://www.danielgm.net/cc/">CloudCompare</a> software</i>
</p>

<p align="justify">
The same alignment conclusions apply here taking into account that both reference and photogrammetric matching points where more complicated to sample in this case. Despite matching points used to estimates the rigid transformation where sampled without great accuracy, the alignment is surprisingly very good. 
</p>

#### Scale factor analysis

<p align="justify">
This section focus on scale factor that is used for research purpose during alignment procedure. Because FOXEL photogrammtric results are metric, this scale factor should remains near one for each considered case. The following tables gives the computed scale factors for the two previous cases : 
</p>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f<sub>Tour-de-Boël</sub> = 0.95486 <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;f<sub>Bastions</sub> = 0.92792

<p align="justify">
Considering that the typical distance between sampled reference points on the <i>Tour-de-Boël</i> case is of the order of <i>10</i> meters, the computed scale factor leads to a typical deviation of <i>0.45</i> meters for the corresponding distance in the photogrammetric results. In the case of <i>Bastions park</i>, the typical distance between reference points is arround 30 meters which leads to an difference of <i>2</i> meters.
</p>

<p align="justify">
In the <i>Tour-de-Boël</i> case, the reference and photogrammetric results points sampling difficulties and accuracy can clearly explain the deviation that is observed through the scale factor computation. In the second case, even if this sampling was more difficult, the deviation on typical length is difficult to explain and has to be searched deeper in the reconstruction process.
</p>

## Conclusion

<p align="justify">
This initial research on FOXEL measures certification leads to very encouraging qualitative results. Taking into account that the presented digitization were captured before having the entire knowledge of land register alignment possibilities, leading us to consider less precise points, this study clearly shows that FOXEL goes toward to right direction for its measures quantitative certification and also clearly shows such a certification methodology is fully accessible.
</p>

<p align="justify">
It is clear that based on the land register data, digitization strategies can be set in order to take the best advantage of accurate points of reference leading to reliable photogrammetric results alignment procedure. In this direction, this study also shows the difficulty of accurate points sampling in photogrammetric results. This leads to the necessity of stronger sampling method establishment for those points that match the land register reference points, typically through panoramic images rather than through points sets.
</p>

<p align="justify">
The rigid transformation estimation method used for photogrammetric results alignment in specific coordinates system clearly leads to a functional method. Nevertheless, this study points out some clear weak points : land register offers accurate planimetric points that are not necessarily given with altimetric value. On the other side, accurates altimetric land register points are not always provided with accurate planimetric values. This leads to the conlusion that a more general alignement procedure has to be establihed.
</p>

<p align="justify">
The consideration on scale factor computation gives access to a very first quantitative certification for FOXEL photogrammetric results. Despite some surprising results on the second considered case, it clearly shows that our points sets are engage toward accurate and metric measure services. Moreover, we were able to show that near-metric points sets can be also scaled using land register reference points.
</p>

<p align="justify">
The presented very first results on orthophotography are also very encouraging. It clearly shows that our reconstruction library is clearly able to bring us to high quality and resolution orthophotography services. The presented orthophotography is simply obtained by cancelling height values after a simple range filtering. Knowing precisely the three-dimensional geoposition of each point offers much more possibilities such as geoid, ellispoid or topography based ortho-projected image services.
</p>

<p align="justify">
As a conclusion, it must be emphasized that <i>SITG</i> mouvement toward <i>OpenData</i> leads to great synergies between public and private sectors (4P).
</p>

<p align="right">
<i>March 11, 2015</i>
</p>

#### Acknowledgement

Geoffrey Cornette, **Adjoint de direction**, Service de la mensuration officielle - Etat de Genève

#### Acknowledgement to reviewers

Stéphane Flotron, **Mathematician Developer**, FOXEL <br />
Pierre Moulon, **Photogrammetry Expert**, FOXEL

#### References

[1] Office fédéral de topographie, _De nouvelles coordonnées pour la Suisse, Le cadre de référence MN95_, Wabern, 1<sup>ère</sup> édition, novembre 2006

[2] K. S. Arun, T. S. Huang, S. D. Blostein, _Least-Squares Fitting of Two 3-D Point Sets_, IEEE transactions on pattern analysis and machine intelligence, vol. pami-9, no. 5, september 1987

[3] Umeyama, S., "Least-squares estimation of transformation parameters between two point patterns," Pattern Analysis and Machine Intelligence, IEEE Transactions on , vol.13, no.4, pp.376,380, Apr 1991