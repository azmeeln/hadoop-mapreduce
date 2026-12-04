# Hadoop MapReduce — MaxTemperature

A MapReduce job that computes the maximum temperature per year from NCDC
weather records, run on a single-node Hadoop cluster. Adapted from the
classic *Hadoop: The Definitive Guide* example.

## Contents

- `src/main/java/` — mapper, reducer, and driver
- `data/1901`, `data/1902` — sample NCDC weather records
- `pom.xml` — Maven build
- `hadoop_setup_notes.txt` — single-node Hadoop install and config steps
- `java_setup_notes.txt` — JDK install steps

## Build

```bash
mvn package
```

## Run

Set up a Hadoop cluster per `hadoop_setup_notes.txt`, then submit the jar.
