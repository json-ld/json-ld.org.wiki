Since it’s original publication in 2014, JSON-LD 1.0 has become an essential format for describing structured data on the World Wide Web. Thanks, in part, to the adoption by schema.org as a recommended format, its use on the Web has grown enormously, used by between 10% to 18.2% of all websites.

<dl>
  <dt><a href="http://webdatacommons.org/structureddata/2017-12/stats/stats.html">Web Data Commons publication in November 2017</a></dt>
  <dd>Of 26,271,491 domains crawled, 2,685,738 contained embedded JSON-LD 1.0.</dd>
  <dt><a href="https://w3techs.com/technologies/details/da-jsonld/all/all">W3Techs reports in January 2018</a></dt>
  <dd>18.2% of all websites use JSON-LD 1.0.</dd>
</dl>

In the time between its original publication by the RDF 1.1 Working Group, the documents have been maintained by
the [JSON for Linking Data Community Group](https://www.w3.org/community/json-ld/) which
has had over 100 participants and filed around
[100 issues](https://github.com/json-ld/json-ld.org/issues?utf8=✓&q=is%3Aissue+created%3A%3E2014-01-01+-label%3Awebsite+-label%3Aplayground+).
In response, the CG has worked to update the specifications and test-suite, accepting
over [90 pull requests](https://github.com/json-ld/json-ld.org/pulls?utf8=✓&q=is%3Apr+created%3A%3E2014-01-01) for a pending CG 1.1 release.
These issues generally relate to allowing more natural JSON idioms to be expressed using JSON-LD:

* Allow contexts to be defined within term definitions (Scoped Contexts) that apply for values of that term (<a href="https://github.com/json-ld/json-ld.org/pull/445">PR 445</a>)
* Index values based on <code>@id</code> and <code>@type</code> (<a href="https://github.com/json-ld/json-ld.org/pull/449">PR 449</a>).
* Allow for deeper nesting of properties and values without introducing semantics (<a href="https://github.com/json-ld/json-ld.org/pull/451">PR 451</a>).
* Require <code>@version</code> announcement to enable new features (<a href="https://github.com/json-ld/json-ld.org/pull/473">PR 473</a>).
* Improve <code>@container</code> description to ensure values always take an array form (<a href="https://github.com/json-ld/json-ld.org/pull/503">PR 503</a>).
* Allow named graphs to be supported as values without the use of the <code>@graph</code> keyword (<a href="https://github.com/json-ld/json-ld.org/pull/549">PR 549</a>).
* Allow all values to be used in a map, through the use of a transparent <code>@none</code> index (<a href="https://github.com/json-ld/json-ld.org/pull/569">PR 569</a>).
</ul>

