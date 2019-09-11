Weekly messages of what is happening in the broader Intake-land

## Wednesday September 11

I am back from leave and will be posting more information as it comes

## Friday July 19

Dask now uses and depends on fsspec; push to increase test coverage ([PR](https://github.com/intake/filesystem_spec/pull/71))

Quansight is building Intake support for omnisci and ibis: https://github.com/Quansight/omnisci/issues/48

## Friday July 12

s3fs and gcsfs now depending on [fsspec](https://github.com/intake/filesystem_spec/) on master, but not yet released

PRs for switching to fsspec for [intake](https://github.com/intake/intake/pull/381) and [dask](https://github.com/dask/dask/pull/5064) in progress, and mostly done

First release of [dfviz](https://github.com/intake/dfviz) on conda-forge

## Friday June 28

Birth of [intake-sroka](https://github.com/intake/intake-sroka) for cloud API services on
google and AWS.

[CESM-LENS](https://github.com/NCAR/intake-esm/issues/94) data coming to intake-esm

[filesystem_spec](https://github.com/intake/filesystem_spec) and [dfviz](https://github.com/intake/dfviz) both moved to the Intake github org. The former is also experimenting with an automatic block-wise cache for all files ( [PR](https://github.com/intake/filesystem_spec/pull/51) )

New [upload](https://intake.readthedocs.io/en/latest/api_user.html#intake.upload) functionality in Intake 

New [parameter editor](https://github.com/intake/intake/pull/365) in the Intake GUI

## Friday June 7

New interesting dataset with careful description of the process of making a conda package: https://github.com/michaelaye/p4catalog (discussion at [this issue](https://github.com/intake/intake/issues/368) about improving the docs)

Podcast.`__init__` interview is out: https://www.pythonpodcast.com/intake-data-catalog-episode-213/

## Friday May 31

intake GUI blog post https://www.anaconda.com/intake-discovering-and-exploring-data-in-a-graphical-interface/

intake-stac first release 0.1 https://github.com/pangeo-data/intake-stac/releases/tag/0.1.0

intake tutorial moves to intake-examples repo https://github.com/intake/intake-examples

## Friday May 24 2019

Intake release 0.5.1

The GSoC student is ready to begin the xarray visualiser project, and has initial thoughts in [this blog](https://hdsingh.github.io/pages/post1.html)

Blog article by jsignell at https://github.com/jsignell/intake-blog/tree/master/gui will appear on the Anaconda site soon

Interview with `podcast.__init__` coming soon

## Friday May 17 2019

intake-esm adds support for [CAFE](https://github.com/NCAR/intake-esm/pull/72), [NCI](https://github.com/NCAR/intake-esm/issues/65) and [ERA5](https://github.com/NCAR/intake-esm/pull/68) data collections

intake and intake-xarray will now import much faster, as imports of required libraries are now deferred until they are needed

A fun attempt at making a general-purpose interactive dataframe visualisation tool based on panel: https://github.com/martindurant/dfviz This may eventually become part of the intake GUI.

An attempt to base the [scikit-multiflow](https://scikit-multiflow.github.io/) streaming machine learning library on the real-time streaming library streamz: https://github.com/scikit-multiflow/scikit-multiflow/pull/113 . Intake is also considering how to incorporate streaming data sources (see below).

## Friday May 10 2019

intake-stac is now listed on the driver plugins page of the Intake docs

GSoC project for interactive visualisation of Xarrays will happen here: https://github.com/intake/xrviz . This will become a panel within the Intake GUI

First attempt at streaming datasets being developed at https://github.com/intake/intake-streamz , based on the [streamz](https://streamz.readthedocs.io/en/latest/) package.

## Friday May 3 2019

Automated catalog page built from pangeo-datastore : https://pangeo-data.github.io/pangeo-datastore/ (this may be temporary and get moved elsewhere); PRs only pass if the new data gets successfully read by Intake, and the page rebuilds automatically upon merge

New binder example for intake-stac : https://mybinder.org/v2/gh/pangeo-data/intake-stac/master?filepath=examples?urlpath=lab

Intake 0.5.0 released

Intake dependencies split for pip install, so that you can get a "minimalist" or "full" version, depending on the need

Examples moved into their own binder-enabled repo : https://github.com/intake/intake-examples

## Friday April 26 2019

[intake-dcat](https://github.com/CityOfLosAngeles/intake-dcat) gets first release, giving access to DCAT data collections as Intake catalogs, including geographic shapes and stats. Such collections are commonly seen for municipal data holdings

[intake-geopandas](https://github.com/informatics-lab/intake_geopandas) released 0.2.2 with more types, partly to support intake-dcat

[intake-stac](https://github.com/pangeo-data/intake-stac) has started to see development 

[intake-esm](https://intake-esm.readthedocs.io/) continues heavy development and frequent releases, including a large effort to adapt to MPI Grande Ensemble ( https://github.com/NCAR/intake-esm/pull/52 ) and starting Gridded Meteorological Ensemble Tool ( https://github.com/NCAR/intake-esm/pull/61 )

In Intake itself, the new GUI is merged, and being iterated on with new docs, leading to a new release shortly. The catalog and entry entities also got extra methods for display and editing.