# Awesome E-commerce Search

A curated list of open source engines, tools, datasets and research for product search: the search box, filters and ranking of an online shop.

Searching a product catalog is not the same as searching documents. Shoppers type short, vague queries ("red trail shoe 44"), expect filters (facets) for size, colour, brand and price that match what is actually in stock, and judge results within a second. Behind a good shop search sit several pieces: a search engine that indexes the catalog, rules or models that understand and rewrite queries, a ranking step that orders results, a way to measure whether a change made results better or worse, and a front end that shows results and facets. This list collects open source projects for each of those pieces, the public datasets used to test product search, and research from teams who build it.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Search engines](#search-engines)
- [Query understanding and rewriting](#query-understanding-and-rewriting)
- [Ranking and learning to rank](#ranking-and-learning-to-rank)
- [Relevance evaluation](#relevance-evaluation)
- [Reference stacks and examples](#reference-stacks-and-examples)
- [Search interface libraries](#search-interface-libraries)
- [Embeddings and vector retrieval](#embeddings-and-vector-retrieval)
- [Agent access](#agent-access)
- [Datasets](#datasets)
- [Research](#research)
- [Related lists](#related-lists)

## Search engines

- [Apache Solr](https://github.com/apache/solr) - Search server built on Apache Lucene, with faceting, query parsers and plugins widely used for shop search.
- [Manticore Search](https://github.com/manticoresoftware/manticoresearch) - Search database for full-text, vector and hybrid search with an SQL interface and faceting.
- [Meilisearch](https://github.com/meilisearch/meilisearch) - Search engine with typo tolerance, faceted filters and hybrid search, designed for search-as-you-type.
- [OpenSearch](https://github.com/opensearch-project/OpenSearch) - Distributed search and analytics engine with full-text, vector and hybrid search, forked from Elasticsearch.
- [Tantivy](https://github.com/quickwit-oss/tantivy) - Full-text search engine library in Rust, inspired by Apache Lucene.
- [Typesense](https://github.com/typesense/typesense) - Search engine with typo tolerance, faceting, synonyms, merchandising rules and vector search.
- [Vespa](https://github.com/vespa-engine/vespa) - Search and recommendation engine that combines text, vector and structured search with ranking models at query time.

## Query understanding and rewriting

- [Querqy](https://github.com/querqy/querqy) - Query preprocessing library for Java search engines, with rules for synonyms, boosting, filtering and query rewriting.
- [Querqy for OpenSearch](https://github.com/querqy/querqy-opensearch) - Plugin that brings Querqy query rewriting to OpenSearch.

## Ranking and learning to rank

- [Elasticsearch Learning to Rank](https://github.com/o19s/elasticsearch-learning-to-rank) - Plugin that runs machine-learned ranking models inside Elasticsearch.
- [Hello LTR](https://github.com/o19s/hello-ltr) - Jupyter notebooks that walk through learning to rank with Solr and Elasticsearch.
- [OpenSearch Learning to Rank](https://github.com/opensearch-project/opensearch-learning-to-rank-base) - OpenSearch plugin for machine-learned ranking models, based on the Elasticsearch plugin.

## Relevance evaluation

- [OpenSearch Search Relevance Workbench](https://github.com/opensearch-project/search-relevance) - OpenSearch plugin for comparing search configurations with query sets, judgments and metrics.
- [Quepid](https://github.com/o19s/quepid) - Web app for collecting relevance judgments and measuring search quality on Solr, Elasticsearch, OpenSearch and other engines.
- [Rated Ranking Evaluator](https://github.com/SeaseLtd/rated-ranking-evaluator) - Offline search quality evaluation tool for Apache Solr and Elasticsearch.
- [Splainer](https://github.com/o19s/splainer) - Sandbox that explains why Solr and Elasticsearch ranked each result where they did.

## Reference stacks and examples

- [CartIQ UI](https://github.com/cartiq-ai/cartiq-ui) - Reference product search front end in Astro with facet filters that report their coverage, offers and comparison, and a mock mode that runs without a key (maintained by the list authors).
- [Chorus](https://github.com/querqy/chorus) - Open source stack for e-commerce search that bundles Solr or OpenSearch with Querqy, a rules editor and relevance tooling, plus sample product data.
- [Vespa sample apps](https://github.com/vespa-engine/sample-apps) - Example Vespa applications, including a shopping use case and a commerce product ranking example.

## Search interface libraries

- [Autocomplete](https://github.com/algolia/autocomplete) - JavaScript library for building autocomplete and search-as-you-type experiences.
- [InstantSearch](https://github.com/algolia/instantsearch) - JavaScript libraries for building search pages with facets, filters and pagination in React, Vue and plain JavaScript.
- [Meilisearch InstantSearch plugins](https://github.com/meilisearch/meilisearch-js-plugins) - Adapter that lets InstantSearch interfaces run on Meilisearch.
- [Search UI](https://github.com/elastic/search-ui) - JavaScript libraries from Elastic for building search interfaces with facets and filters.
- [Searchkit](https://github.com/searchkit/searchkit) - Library that runs InstantSearch interfaces on Elasticsearch and OpenSearch.
- [Typesense InstantSearch adapter](https://github.com/typesense/typesense-instantsearch-adapter) - Adapter that lets InstantSearch interfaces run on Typesense.

## Embeddings and vector retrieval

- [Faiss](https://github.com/facebookresearch/faiss) - Library for efficient similarity search and clustering of dense vectors.
- [Generalized Contrastive Learning](https://github.com/marqo-ai/GCL) - Training framework and the Marqo-GS-10M dataset for multimodal product retrieval and ranking.
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database with payload filtering, often used for semantic product search.

## Agent access

- [cartiq-mcp](https://github.com/cartiq-ai/cartiq-mcp) - MCP server that gives AI agents product search with hard facet filters, offers and comparison through the CartIQ API; needs an API key (maintained by the list authors).

## Datasets

- [Shopping Queries Dataset](https://github.com/amazon-science/esci-data) - Amazon's large benchmark of difficult product search queries with relevance labels (Exact, Substitute, Complement, Irrelevant) in three languages.
- [Shopping Queries Image Dataset](https://arxiv.org/abs/2405.15190) - Paper and dataset that add product images to the Shopping Queries Dataset for multimodal search research.
- [WANDS](https://github.com/wayfair/WANDS) - Wayfair product search relevance dataset with human relevance judgments for queries over furniture and home products.

## Research

- [Exploring Query Understanding for Amazon Product Search](https://arxiv.org/abs/2408.02215) - Paper studying how query understanding components affect ranking in Amazon product search.
- [Generalized Contrastive Learning for Multi-Modal Retrieval and Ranking](https://arxiv.org/abs/2404.08535) - Paper introducing a training method and dataset for ranking products by text and image.
- [Modeling Product Search Relevance in e-Commerce](https://arxiv.org/abs/2001.04980) - Paper proposing a model that predicts how relevant a product is to a search query.
- [Semantic Product Search](https://arxiv.org/abs/1907.00937) - Paper (KDD 2019) describing a neural model for matching queries to products at Amazon.
- [Shopping Queries Dataset: A Large-Scale ESCI Benchmark](https://arxiv.org/abs/2206.06588) - Paper describing the Shopping Queries Dataset and its three benchmark tasks.

## Related lists

- [Awesome Product Data](https://github.com/cartiq-ai/awesome-product-data) - Tools, standards and data for extracting and matching product data (maintained by the list authors).
- [Awesome Search Relevance](https://github.com/o19s/awesome-search-relevance) - Tools and resources for people who work on search relevance and information retrieval.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by cartiq-ai, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
