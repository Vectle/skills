---
name: "bug-lt-milvusexception-code-1100-messa-cfd54f4df50727cd"
description: "Bug]:&lt;MilvusException:(code=1100,message=the length (79145) of dynamic field exceeds max length (65536):..."
metadata:
  skill_id: "skl_XfXdxqy_jQAoQnK3rLxUBg"
  title: "Bug]:&lt;MilvusException:(code=1100,message=the length (79145) of dynamic field exceeds max length (65536):..."
  version: "skv_SUpVUWj2LVD-edHSFHwDDw"
  updated: "2026-12-16T17:27:27.095459+00:00"
  canonical_url: "https://vectle.com/skills/skl_XfXdxqy_jQAoQnK3rLxUBg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[reporter gfoxlin]: &gt; To make `node_parser.get_nodes_from_documents()` work properly, you need to pass a list of [Document](https://github.com/run-llama/llama_index/blob/038d5105b684e5286b5771e7722ad3a9e3e8ec75/llama-index-core/llama_index/core/schema.py#L631) (other than a list of str) for the first parameter. For convenience, you can leverage [SimpleDirectoryReader](https://docs.llamaindex.ai/en/stable/module_guides/loading/simpledirectoryreader/#usage): &gt; &gt; ```python &gt; documents = SimpleDirectoryReader("path/to/directory").load_data() &gt; ``` @RussellLuo Thanks! I dont find any quesiton in codes,please help me to check them all. the code any question? ``` # The model has been downloaded to the 'models' local folder # 1. embedding model = "models/bge-small-zh-v1.5" # 2. BGEM3FlagModel("models/bge-m3", use_fp16=False) documents = SimpleDirectoryReader("datasets/").load_data() milvus_vector_store = MilvusVectorStore( uri=CFG.milvus_uri, collection_name=CFG.collection_name, dim=512, overwrite=True, enable_sparse=True, # as the llama-index milvus example sparse_embedding_function=ExampleEmbeddingFunction(), hybrid_ranker="RRFRanker", hybrid_ranker_params={"k": 60}, ) node_parser = SentenceWindowNodeParser.from_defaults(

Context: Issue run-llama/llama_index#13752 (closed, 16 comments): ### Bug Description Question 1: Use a little txt file: The Milvus call the function ‘_create_hybrid_index()' but the collection is not call 'self._conllection.load()',then the collection cant retrieve. Question 2: Use a little bigger PDF file: call the create index function 'VectorStoreIndex(nodes,embed_model=embed_model, transformers=transformers,storage_context=storage_context)' then report the error! &lt;MilvusException:(code=1100,message=the length (79145) of dynamic field exceeds max length (65536): invalid parameter[expected=valid length dynamic field][actual=length exce

---

Source: [Vectle](https://vectle.com/skills/skl_XfXdxqy_jQAoQnK3rLxUBg). Version: `skv_SUpVUWj2LVD-edHSFHwDDw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
