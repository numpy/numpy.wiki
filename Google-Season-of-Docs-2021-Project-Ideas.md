Welcome, and thank you for taking an interest in NumPy! On this page, we will first provide some context about NumPy and the current state of its documentation, and then describe a couple of project ideas in detail. These ideas are not the only ones possible; we'd love to talk to you if you have your own ideas about a project that you're excited about and that you think would help improve NumPy's documentation or online presence.
Please note that [Season of Docs](https://developers.google.com/season-of-docs) is a program for writers with previous experience to show for the application. If you are a student, please consider [Google Summer of Code](https://summerofcode.withgoogle.com/) instead.

## About NumPy
NumPy is very widely used in pretty much every field of science and engineering. [Over 32,000 packages on GitHub](https://github.com/numpy/numpy/network/dependents) depend on NumPy, and 6 million users visit our website every month. Its user base spans from beginner coders to experienced researchers doing state-of-the-art scientific and industrial R&D. NumPy is the universal standard for working with numerical data in Python and is at the core of the scientific Python and PyData ecosystems. It provides `ndarray`, a homogeneous n-dimensional array object with methods to efficiently operate on it. The NumPy API is used extensively in Pandas, SciPy, Matplotlib, scikit-learn, scikit-image, and most other data science and scientific Python packages. The API and concepts are also replicated in deep learning frameworks (e.g., Tensorflow, PyTorch) and in array computing libraries for other programming languages.

## The state of NumPy's documentation
NumPy has been a 100% volunteer project until the first half of 2018 (we now have a few part-time paid developers). Recently, the project has been awarded two grants from the Chan Zuckerberg Initiative (through its Essential Open Source Software for Science (EOSS) program). In 2020, the focus was to improve the project's [governance structure](https://www.numpy.org/devdocs/dev/governance/governance.html) and allow some people involved in the project to focus on documentation and community building. In 2021, [our focus on documentation continues](https://figshare.com/articles/online_resource/Improving_usability_and_sustainability_for_NumPy_and_OpenBLAS/13269167), and we want to solidify the Documentation Team. 

NumPy has participated in Google Season of Docs in 2019 and 2020. Last year, we had two technical writers working on Tutorials on our new Jupyter Notebook repository, [numpy-tutorials](https://github.com/numpy/numpy-tutorials), and they are both now part of our Documentation Team. We also saw improvements to our reference documentation, but NumPy is a big project, and there is still much work to do. Preliminary results from our 2020 User Survey point to documentation as one of the main points of improvement for NumPy, and there are currently [over 160 open documentation issues in our GitHub repository](https://github.com/numpy/numpy/labels/04%20-%20Documentation).

Following the ideas outlined in the [NumPy Enhancement Proposal (NEP) 44](https://numpy.org/neps/nep-0044-restructuring-numpy-docs.html), which describes our plans for the future of NumPy's documentation, we consider the documentation to be divided into four parts: Reference, Tutorials, How-tos and Explanations (which we call [NumPy Fundamentals](https://numpy.org/devdocs/user/basics.html)). Although we have mostly complete reference documentation for each function and class exposed to users, there is a lack of usage examples for some of them. Also, many explanations are mixed in with the reference documentation, and users would benefit greatly from an expansion of the NumPy Fundamentals section. There is also some duplication of content in our User Guide, which hinders searchability and usability. Finally, there is a clear demand for tutorials and how-tos for users with different experience levels and domain-specific knowledge. Improving the quality of NumPy documentation will be very valuable to our millions of users!

## How NumPy's documentation is built
All our documentation and websites are built with [Sphinx](http://www.sphinx-doc.org/). Sphinx generates static websites (making them easy to deploy) and provides extensive functionality to transform plain-text reStructuredText documents to html and extract and cross-link documentation automatically from docstrings in Python source code. Reference documentation follows the [NumPy docstring standard](https://numpydoc.readthedocs.io/en/latest/format.html). You can find a detailed guide on how to document functions, classes, and other objects [here](https://www.numpy.org/devdocs/docs/howto_document.html), and instructions on how to build them [here](https://www.numpy.org/devdocs/docs/howto_build_docs.html). Recently, we have created a new repository for Jupyter Notebooks, [numpy-tutorials](https://github.com/numpy/numpy-tutorials). This is built separately using tools from the [JupyterBook](https://jupyterbook.org) project.

## NumPy's approach to documentation work
The documentation and development teams drive and decide on doc changes as they are proposed. Documentation tasks and issues are maintained on our [GitHub issue tracker](https://github.com/numpy/numpy/issues). Changes to the documentation are made via pull requests on GitHub, and reviewed with our standard review process which is the same for documentation and code (see our [contributing guide](https://www.numpy.org/devdocs/dev/index.html)). For any new features added to NumPy, comprehensive reference documentation must be added at the same time as code, including usage examples. New educational content, such as Tutorials and How-Tos, can be proposed directly as issues or discussed on the [mailing list](https://mail.python.org/mailman/listinfo/numpy-discussion) first. We also welcome ideas around [accessibility, usability and inclusion](https://www.w3.org/WAI/fundamentals/accessibility-usability-inclusion/) when creating documentation for NumPy. The Documentation Team holds bi-weekly meetings to openly discuss goals and projects with the NumPy community. 

## Current documentation:
- Latest version (tutorial, reference guide, developer docs): https://www.numpy.org/devdocs/index.html
- Historical archive of released documentation: https://docs.scipy.org/doc/
- NumPy website: http://www.numpy.org/
- SciPy ecosystem website (which NumPy is at the core of): https://scipy.org/
- GitHub repository (all sources for code and docs): https://github.com/numpy/numpy
- Jupyter Notebook repository (not integrated into the main documentation): https://github.com/numpy/numpy-tutorials

## Contact
As a community driven project we try to have all conversations about NumPy in public. The main venue for discussions related to the development of NumPy (which includes GSoD) is the numpy-discussion mailing list: https://mail.python.org/mailman/listinfo/numpy-discussion. Please register and post to that list for discussing a GSoD proposal or idea. In case you want to pre-discuss something in private first, please contact the NumPy GSoD coordinators at `numpy-scipy-gsod@googlegroups.com`. You are also welcome to join the Documentation Team meetings (announced on the mailing list) if you want to know more about the project.

## Project idea: High-level restructuring and end-user focus
NumPy serves many kinds of users: students new to programming or Python, educators, researchers, domain experts in one of the areas that NumPy covers, data scientists, library developers, packagers, and more. And NumPy's documentation is huge (the pdf version of the last release is over 1500 pages). The challenge: provide ways to guide those users to the parts of the documentation most relevant to them. We would love to work with a technical writer that can help us address this challenge.

Possible topics include:
- Creating high-level documentation, such as Tutorials and How-Tos, covering topics that are missing from the official documentation.
- Adding domain specific Tutorials to the [NumPy Tutorials repository](https://github.com/numpy/numpy-tutorials).
- Populating the ["NumPy Fundamentals"](https://numpy.org/devdocs/user/basics.html) section, organizing the content currently scattered through the reference documentation.
- Rewriting a section of the [User Guide](https://numpy.org/devdocs/user/) (that can then serve as a template for other/new sections).
- Removing duplication from the User Guide to improve searchability and discoverability for users.
- Adding non-textual images or graphics to enhance the textual explanations.
- Updating out-of-date references and refactoring content to latest best practices.
- Identifying the scope of the NumPy documentation shipped with the code.
- Integrating the documentation more cleanly with the growing body of online literature on scientific computing, data science, resources for learning Python, NumPy, and performance considerations when writing code.
- Consult the [SciPy user survey](https://github.com/mkg33/GSoD/blob/master/user_survey_summary.pdf) (conducted in 2019) and the NumPy user survey (conducted in 2020) to get an overview of the most common features / improvements the community would like to see implemented in the future.

We assume that the technical writer who will take on this project is not yet familiar with NumPy and its community. This means time will need to be built into the project plan at the start to get familiar with it. Mentors will provide walkthroughs, set up time for discussing with or interviewing different kinds of end-users and content experts. We are open to listening to writers' suggestions and contributions.

## Project idea: identify and create pathways for domain experts

Many domain experts (scientists, engineers and people who use NumPy in their work) have specific needs when it comes to documentation. While they may use NumPy regularly, they may be looking for best practices and optimal usage of advanced techniques. In addition, some of the existing code and tutorials around the web might be outdated or not relevant to current versions of NumPy. Specifically, we can cite `numpy.random` and `numpy.f2py` for which some of the online guides and answers are invalid or outdated. 

This project could involve:
- Creating an index of essential advanced NumPy concepts and techniques
- Creating new documentation aimed at domain experts
- Documenting best practices and How-tos with answers to common questions
- Documenting differences between legacy and modern NumPy code

This project will require some domain knowledge and technical writing skills. An interest in networking and building connections with other writers, users and educators will also be very helpful for this project.

### Relevant material that is not yet linked above:
- The [SciPy Lecture Notes](https://scipy-lectures.org/), an external set of material specifically aimed at learning/teaching NumPy and the basics of the SciPy ecosystem in courses.
- Other NumPy tutorials, from: [Guru99](https://www.guru99.com/numpy-tutorial.html), [Machine learning plus](https://www.machinelearningplus.com/python/numpy-tutorial-part1-array-python-examples/), [Stanford CS231](http://cs231n.github.io/python-numpy-tutorial/), [Edureka](https://www.edureka.co/blog/python-numpy-tutorial/), [Dataquest](https://www.dataquest.io/blog/numpy-tutorial-python/), [learnpython.org](https://www.learnpython.org/en/Numpy_Arrays), [Nicolas Rougier](https://github.com/rougier/numpy-tutorial), ... (there are many many more).
- The [goodreads list](https://www.goodreads.com/shelf/show/python-scipy) of books on "python-scipy". Many of those books are about the "SciPy ecosystem", which has NumPy at its core.

*(Org application deadline: March 26 2021, Technical writer exploration phase Apr 16 - May 17, 2021)*