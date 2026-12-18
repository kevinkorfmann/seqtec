Bracken
=======

Overview
--------

Bracken (Bayesian Reestimation of Abundance with KrakEN) refines taxonomic
abundance estimates from Kraken2 classification reports. Kraken2 assigns reads
to the lowest common ancestor when k-mers match multiple taxa, which can
inflate counts at higher taxonomic levels. Bracken uses a Bayesian model built
from the read-length distribution of each genome in the database to
probabilistically redistribute reads from higher-level taxa down to species
(or genus) level, producing more accurate relative abundance estimates.

Installation
------------

.. code-block:: bash

   mamba install -c bioconda bracken

Basic Usage
-----------

Bracken needs a k-mer distribution file for the chosen read length inside the
Kraken2 database directory. The pre-built Kraken2 databases already ship
these files for read lengths of 50, 75, 100, 150, 200, 250, and 300 bp, so no
build step is required. Choose the value closest to your read length; for
long reads use 300.

.. code-block:: bash

   # Estimate species abundance (pre-built database, long reads)
   bracken -d kraken2_db/ \
     -i report.txt \
     -o bracken_output.txt \
     -r 300 -l S -t 10

A different read length requires a database you built yourself with
``kraken2-build``, because ``bracken-build`` reads the library FASTA files
that the pre-built archives do not include:

.. code-block:: bash

   # Optional: generate a distribution for another read length (one-time)
   bracken-build -d my_kraken2_db/ -t 8 -k 35 -l 1000

Key Parameters
--------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Flag / option
     - Description
   * - ``-d``
     - Path to the Kraken2 database directory (must contain a
       ``database<N>mers.kmer_distrib`` file for the read length given with
       ``-r``).
   * - ``-i``
     - Input Kraken2 report file (the ``--report`` output from Kraken2).
   * - ``-o``
     - Output file for re-estimated abundance values.
   * - ``-r``
     - Read length of the k-mer distribution to use (default 100). Must match
       a distribution file present in the database, i.e. the ``-l`` value
       passed to ``bracken-build``.
   * - ``-l``
     - Taxonomic level for re-estimation: ``S`` (species), ``G`` (genus),
       ``F`` (family), ``O`` (order), ``C`` (class), ``P`` (phylum),
       ``D`` (domain).
   * - ``-t``
     - Minimum number of reads assigned to a taxon to include it in the
       output. Taxa below this threshold are excluded.

Expected Output
---------------

* ``bracken_output.txt`` -- tab-delimited file with columns for taxon name,
  taxonomy ID, taxonomy level, Kraken-assigned reads, added reads (from
  redistribution), new total reads, and fraction of total reads. Each row
  represents one taxon at the requested level.
* ``bracken_output.txt_bracken_species.kreport`` -- an updated Kraken-style
  report reflecting the re-estimated abundances, suitable for downstream
  visualisation tools.

See Also
--------

* :doc:`kraken2` -- the upstream classifier that produces the input report for
  Bracken
* :doc:`krona` -- interactive taxonomic visualisation of Bracken or Kraken2
  results
