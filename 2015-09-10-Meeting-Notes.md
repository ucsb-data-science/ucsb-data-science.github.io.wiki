
catch up last time:
- Mai ggplot2. BB: see [ggplot2 cheat sheet](https://www.rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf)

Mai showed a [A Better Default Colormap for Matplotlib | SciPy 2015 | Nathaniel Smith and Stéfan van der Walt - YouTube](https://www.youtube.com/watch?v=xAoljeRJ3lU).
- default "jet" does poorly, eg doctors looking at patient data ([Borkin et al 2011](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6065015&tag=1))
- Matlab switched default to "parula"
- 3 receptors so showing spectra, RGB, whitespace normalization
- CIE L*a*b (1976):
  ```python
  Lab = matrix @ ((XYZ / XYZ_w) ** (1/3))
  ```
- CIECAM02, CAMO2-UCS: builds on estimating brightness and color distance
- color blindness
  ```python
  pip install viscm
  python -m viscm view jet
  ```
- Demo: circular colormap
  ``python
  N = 100
  ```
- colorblind and greyscale friendly: dark-blow-to-light-yellow
  ```python
  pip install colorspacious
  python
  ```
- new "viridis", after a snake
- Matplotlib 2.0 = 1.0 + better styles

[ColorBrewer: Color Advice for Maps](http://colorbrewer2.org/)
- qualitative
- sequential
- diverging

- BB: also [The end of the rainbow? Color schemes for improved data graphics - Light - 2004 - Eos, Transactions American Geophysical Union - Wiley Online Library](http://onlinelibrary.wiley.com/doi/10.1029/2004EO400002/full)

- RColBrew.R

```r
library('RColorBrewer')
display.brewer.all() # to display all color palettes

cols = brewer.pal(4, 'BuPu')  # take 4 colors from the blue purple palette
pal  = colorRampPalette(cols) # interpolate the 4 colors to return a function

```

- Stanford paper on qualitative
- [iWantHue](http://tools.medialab.sciences-po.fr/iwanthue/)
- [Practical Rules for Using Colors](www.perceptualedge.com/articles/visual.../rules_for_using_color.pdf
)

- BB: can also write to PDF, and edit in Illustrator