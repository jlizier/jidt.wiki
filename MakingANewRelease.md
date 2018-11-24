_Process to follow on making a new release of JIDT_

## Introduction

This page, intended for developers, outlines the process we follow in making a new release of JIDT:

 1. Check the PDFs for all Demos in the repository are up to date
 1. Update build.xml for the new version number
 1. Update readme-template.txt and README.md with release notes etc
 1. Build the releases in a clean checkout. Do a tar.gz also next time so that execute permissions on jar and sh files remain (they don't in zip)
 1. Check sha1 of the new release: `sha1sum infodynamics-dist-1.0.zip`
 1. Post release zip/tar.gz to both:
     1. github new release
     1. lizier.me, and make new download counter pages ready for it and chmod them via ssh access to the web hosting.
 1. Post the Javadocs to lizier.me and link from our [Documentation](Documentation) page
 1. Link to the new code on the [Downloads](Downloads) page, [Installation](Installation) page and the front page of the github site
 1. Update news on front page of github with release notes and about the release (need to mirror these on top page of wiki, and the github.io site)
 1. Mail the mailing list
 1. Tweet about the new release
 1. Update jar to clojars