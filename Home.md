# VDMS: Your Favourite Visual Data Management System

VDMS is a tiered storage system design to enable storing and
processing of large scale visual data.
We use an in-persistent-memory graph database developed in
our team called Persisten Memory Graph Database (PMGD) as the metadata tier
and we are exploring the use of TileDB and other formats for
images, visual descriptors, and videos as part of our Visual Compute
Library (VCL). This project aims to research the use of a scalable multi-node
graph based metadata store as part of a hierarchical storage framework
specifically aimed at processing visual data, and also it includes an
investigation into the right hardware and software optimizations to store and
efficiently access large scale (pre-processed) visual data.

## Motivation

Data access is swiftly becoming a bottleneck in visual data processing,
providing an opportunity to influence the way visual data is treated in the
storage system. To foster this discussion, we identify two key areas where
storage research can strongly influence visual processing run-times:
efficient metadata storage and new storage formats for visual data. We
propose a storage architecture designed for efficient visual data access
that exploits next generation hardware and give preliminary results showing
how it enables efficient vision analytics.

Here is our [ATC HotStorage '17 Position Paper](https://www.usenix.org/system/files/conference/hotstorage17/hotstorage17-paper-gupta-cledat.pdf).
Also, take a look at our [presentation](https://www.usenix.org/conference/hotstorage17/program/presentation/gupta-cledat).
