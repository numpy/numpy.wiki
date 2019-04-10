NumPy and the Google Season of Docs
===================================

[NumPy](https://github.com/numpy/numpy), the fundamental package for scientific computing in Python, not only provides a technical solution for storing and working with homogeneous data in Python, but its [extensive documentation](http://www.numpy.org/devdocs/index.html) provides a wealth of knowledge about accepted best practices for low-level processing in the hottest area of computing today: data science.

NumPy would like help honing its documentation through the [Google Season of Docs](https://developers.google.com/season-of-docs/) project. If you are a documentation specialist with an interest in data science, please help us out.

Here are a few ideas to solve specific pain points.

Restructure the Documentation
-----------------------------

The documentation has grown over time, and needs some reorganization. Some content pages are too long and should be [broken into heirarchies](http://www.numpy.org/devdocs/reference/ufuncs.html). Some of the [internal table of content](http://www.numpy.org/devdocs/reference/routines.html) pages could also be organized into heirarchies of related functionality. The applicant would work with the mentors to redesign the structure, making it more friendly and better adapted to non-desktop viewing.

Adding Non-Textual Elements
---------------------------

The documentation is primarily textual. But many of the concepts such as [indexing](http://www.numpy.org/devdocs/user/basics.indexing.html) or [structured arrays](http://www.numpy.org/devdocs/user/basics.rec.html) could use images or graphics to enhance the text explanations.

Links to External References
----------------------------

Some of the routines, especially around the more sophisticated functionality like [Fourier transforms](http://www.numpy.org/devdocs/reference/routines.fft.html?highlight=fft#module-numpy.fft) do reference external sources. While current when the pages were written, some of these are no longer reflect best current practice or even the true sources of the newer code currently used. Others are [lacking references](http://www.numpy.org/devdocs/reference/routines.polynomials.legendre.html). The applicant would work with the mentors and content experts from the community to better define the true current sources of algorithms used in NumPy.

Tightening Up Confusing Language
--------------------------------

NumPy has been around a long time. Version 1.4 [released in 2009](https://github.com/numpy/numpy/tags?after=v1.5.0rc1). is still in use on some platforms. The documentation is peppered with references to older versions of [NumPy](www.numpy.org/devdocs/reference/generated/numpy.diagonal.html). Some of these references are out-of-date since the versions are no longer used, and others should be de-emphasized as notes at the end of the page. The applicant would work with the mentors to tighten up deprecation statements and other confusing language.