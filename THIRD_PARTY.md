# Third-party provenance

The public demo does not bundle model weights, native executables or the upstream repository. They are downloaded to git-ignored `.runtime/` paths from pinned official URLs.

- **SparkACEHarness**, XHToken: Apache License 2.0, pinned commit `45b8d5fa06f744e035667becd115bef1b1b212e1`. [License](https://github.com/XHToken/spark-ace-harness/blob/45b8d5fa06f744e035667becd115bef1b1b212e1/LICENSE). Native `StructuredSkillExecutor`, `python-process`, Python execution runtime and `localModelAssets` are used unmodified.
- **Spark-X2.6-1.7B-GGUF**, XHToken: Apache License 2.0 per [pinned model card](https://huggingface.co/XHToken/Spark-X2.6-1.7B-GGUF/blob/547ea7e236a6021ff027eab8e393f1bc38b6de81/README.md). The Q4_K_M GGUF is downloaded only after owner approval.
- **llama.cpp** runtime: official SparkACEHarness Windows runtime release, which pins the source fork/commit and upstream base in its manifest. Its bundled licenses remain in the downloaded runtime package. No claim is made to authorship of inference/runtime code.
- **Python packages**: jsonschema and its declared dependencies, installed from public PyPI into the isolated virtual environment; their upstream licenses remain in that environment. `requirements.txt` records the actual versions.

All new demonstration code and synthetic datasets were AI-generated under the account owner's task authorization. No client deck, paid stock material or real client identity appears in the input set.
