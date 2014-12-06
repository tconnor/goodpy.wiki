To maximize the usage of GoodPy, the following conventions should be observed during observation.

1. Finding images with the slit removed should contain 'img' (not case-sensitive) in the file name, preferably at the end (e.g. 0021.N4122_img.fits).

2. Finding images with the slit inserted should contain 'slit' (not case-sensitive) in the file name, preferably at the end (e.g. 0022.N4122_slit.fits).

3. Wavelength calibration image should contain the name of the calibration arc (although only FeAr is currently supported, other lamps can easily be included) in the file name (again, not case-sensitive), once again preferably at the end (e.g. 0023.N4122_FeAr.fits)

4. Flux calibration images should contain 'qtz' (not case-sensitive) in the file name, preferably at the end (e.g. 0024.N4122_QTZ.fits)

5. No special string is needed for science images, although 'img', 'qtz', 'slit', and 'fear' should not be contained the image name (e.g. 0025.StarsLitUp.fits contains 'slit' and would be treated as a slit finding image).

The basic form expected by GoodPy is:
NUMBER.OBJECT{_TYPE}.fits
