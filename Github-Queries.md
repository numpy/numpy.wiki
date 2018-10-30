## Common queries that can be used to focus on problematic work.

This is for searching github.com, common git commands and problems can be found in [this repo](https://github.com/git-tips/tips)

Basic github search info is on [their page](https://help.github.com/articles/using-search-to-filter-issues-and-pull-requests/), here we provide some convienient clickable links

### Open pull requests that have at least one approval
https://github.com/numpy/numpy/pulls?utf8=%E2%9C%93&q=state%3Aopen+type%3Apr+review%3Aapproved

### Open pull requests sorted by least-commented. Exposes PRs that have not gotten any feedback

https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acomments-asc

### Open pull requests sorted by most-commented. Maybe time to close/merge and move on?

https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acomments-desc

### Open pull requests sorted by oldest

https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Acreated-asc

### Open pull requests sorted by least-recently-updated

https://github.com/numpy/numpy/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc

### Open pull requests with no labels

https://github.com/numpy/numpy/pulls?q=is%3Aopen+is%3Apr+no%3Alabel




