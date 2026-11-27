## Hi, I'm Mertcan

Data engineer in Istanbul. I build distributed ETL on Spark and run the big data platforms underneath it.

- Now: operating multi-petabyte Hadoop/Impala platforms for Vodafone Türkiye at Bentego, migrating Hive workloads to PySpark and Airflow.
- Before: Data Engineer at Huawei R&D Turkey. PySpark ETL on a 544-core cluster, a Cython-based LTE/NR trace decoder, and LLM, ASR and diffusion pipelines in air-gapped GPU environments.
- Studying: M.Sc. in Computer Science at Ege University, thesis on unsupervised defect detection from multivariate process data.

### Stack

Python, SQL, Bash, PySpark, Airflow, Kafka, Hadoop (HDFS, YARN), Hive, Impala, Cloudera, Docker, Ansible, Prometheus, Grafana, FastAPI, PostgreSQL, Redis, PyTorch, Hugging Face

### Projects

- [spark-etl-validation](https://github.com/mkqberry/spark-etl-validation): moving a Hive-style SQL transform to PySpark and proving both return the same rows before cutover.
- [airflow-data-quality-checks](https://github.com/mkqberry/airflow-data-quality-checks): one Airflow DAG for daily partition checks with a MAD baseline, missing and stale partitions, late arrivals and backfill.
- [capacity-forecast-report](https://github.com/mkqberry/capacity-forecast-report): capacity threshold forecasts with Monte Carlo and an LLM summary whose numbers are checked against computed facts.

These use synthetic data and rebuild patterns from my day-to-day work.

### Selected work

- Spark ETL tuning: bin-packing file distribution and resource tuning gave about 3x throughput on about 1 TB per day.
- Telecom trace processing: Cython-compiled ASN.1 decoders with a PyArrow writer, run across the cluster.
- Voice intelligence pipeline: diarization, intent detection and customer profiling over customer service calls with LLMs.
- Capacity forecasting: a daily HDFS capacity report with a probabilistic forecast of threshold dates and an LLM-written summary.

### Contact

[LinkedIn](https://www.linkedin.com/in/mertcankarakoc/) | karakocmertcan@gmail.com
