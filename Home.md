This is a tool to analyze Fluorescence Lifetime Imaging Microscopy (FLIM) data.
See <a href=https://en.wikipedia.org/wiki/Fluorescence-lifetime_imaging_microscopy>Wikipedia</a> for
an introduction on the technique.

It supports Quadrant-Anode (QA) data, recorded using Europhoton's detector,
as well as PicoQuant's pt3 format. ASCII data can be read as well.

The fitting of the fluorescence lifetime is done using Poissonian Maximum-
Likelihood-Estimation (MLE) according to:

<a href=https://doi.org/10.1038/nmeth0510-338>Ted A Laurence & Brett A Chromy:
Efficient maximum likelihood estimator fitting of histograms
Nature Methods 7, 338–339	(1 May 2010)</a>

The result of a FLIM analysis could look like the following picture, taken from <a href=https://github.com/mattarroz/flimanalysis/wiki/DA_matthias_reis.pdf>my diploma thesis</a>, showing the cyanobacterium <a href="http://archaea.ucsc.edu/cgi-bin/hgGateway?db=therElon"> *Thermosynechococcus elongatus* </a>:
<br>
![flim](https://github.com/mattarroz/flimanalysis/wiki/flim.png)

Images depicting the intensity and lifetime changes before (t < 0 s) and after
(t > 0 s) photobleaching. The image series a-c) show the normalized amplitudes of a
fit to the data based on a model of three exponentials. The lifetimes of the respective
components are indicated on top of each image. d) shows the average lifetime ![f1].
e) is a fluorescence intensity only picture. The ROIs used for global analysis are shown
in f).

Further information can be found in <a href=https://github.com/mattarroz/flimanalysis/wiki/DA_matthias_reis.pdf>my diploma thesis</a>.

Details of the setup are published in the following paper:

Vitali, M., Reis, M., Friedrich, T., & Eckert, H. J.: A wide-field multi-parameter FLIM and FRAP setup to investigate the fluorescence emission of individual living cyanobacteria.
<a href="https://www.spiedigitallibrary.org/conference-proceedings-of-spie/7376/1/A-wide-field-multi-parameter-FLIM-and-FRAP-setup-to/10.1117/12.871520.short?SSO=1">Laser Applications in Life Sciences 2010 (pp. 737610-737610). International Society for Optics and Photonics</a>.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=%5Csum_j%20%5Calpha_%7Bj%7D%20%5Ctau_%7Bj%7D%20