**Q1:** What is the reasoning behind wrapping Caches and reducing their interface with [`WerkzeugCacheWrapper`](https://github.com/Capitains/Nautilus/blob/0.0.7-dev/capitains_nautilus/flask_ext.py#L14)?<br>
**A1:** <br>

**Q2:** Is there a reason to use `capitains_nautilus.cache.BaseCache` rather than the Werkzeug implementation?<br>
**A2:**<br>

**Q3:** Do you have any profiling/benchmarking on the performance of `get_text`,`get_passage` and `transform` in [`r_passage`](https://github.com/Capitains/flask-capitains-nemo/blob/1.0.0b-dev/flask_nemo/__init__.py#L549)?<br>
**A3:** <br>

**Q4:** Would `r_passage` be used in document-level queries, e.g. when requesting the [TOC for Smith](http://cts.perseids.org/read/pdlrefwk/viaf88890045/003/perseus-eng1/)?<br>
**A4:** Apparently not, the route for that should be `r_version`<br>

