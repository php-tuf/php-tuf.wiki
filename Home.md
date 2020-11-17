# Resources
* [Drupal.org + TUF Signing architecture diagram](https://docs.google.com/drawings/d/1dtcGZ6VTy8Q34pGfy72ioJpkCPfKz6yzgBPdjr3UjhA/edit)
* [DTS initial proposal for PHP-TUF](https://docs.google.com/document/d/1Kbe_0wtvD6DN2KbPB3sXmfN6KAXen6MJJtvuDfDRAYs/edit#heading=h.29ccxp82o0qz) 

# PHP-TUF contribution meeting and sprint history

## Sprint 3: November 10-14, 2020 ##

### Recap

### Discussion session recordings
* PHP-TUF Contribution Week #3 - Day 1 - Kick off and stand -up: 
    * https://youtu.be/aGR68-HYM8U 
* PHP-TUF Contribution Week #3 - Day 3 - Stand-up:
    * https://youtu.be/ahBa80Wb3UQ 
* PHP-TUF Contribution Week #3 - Day 4 Part 1 - Stand up: 
    * https://youtu.be/W2rkh6asyQ4 
* PHP-TUF Contribution Week #3 - Day 4 Part 2 - Server-Side: 
    * https://youtu.be/MDwBt890ffE


### Meeting minutes


## Sprint 2: September 8-10, 2020 ##

### Recap

### Discussion session recordings

* PHP-TUF Contribution Week #2 - Day 1 Kick-off and Stand-up
    * https://youtu.be/N4jEOkgC7bA 
* PHP-TUF Contribution Week #2 - Day 2 - TUF Validation for Composer - Summary screenshare
    * https://youtu.be/GWwogANFnH4 
* PHP-TUF Contribution Week #2 - Day 2 - Extended Composer/TUF discussion
    * https://youtu.be/LpeCxLApHNY 

### Meeting minutes
#### Agenda Sept. 10
*   Ted: Working with Peter on the metadata validation 
    *   Today:
        *   Continuing to work on meta data validation
        *   Adjusting validators to be okay with both target/non-target file validation
        *   Keeping to that scope in this pull request
            *   Follow up issue for expanding getters
        *   Question: Intersection between role db and metadata getters
            *   We could grab directly from validated meta data or have the role db do that? 
*   Mike: Re: TUF - still trying to get the Composer plugin operational with the basic static Composer and TUF repository 
    *   Got sidetracked yesterday with an unrelated feature request for Composer
    *   Today:
        *   Finishing up first Composer plugin implementation 
        *   Pass it off/review with David to look at the cloud functions for a real tough repo proxy for Composer
*   David: Got in the fixture changes and the script to tear-down and set up a fresh repo locally - with all properties we want to express 
    *   Our tests are already using the updated fixtures at least to the extent we were for previous fixtures
    *   Chatted about mapping the operations for Composer 2 to rely on TUF as source of trust
        *   Today:
            *   Carrying forward the torch on Composer and TUF trust conversation
*   Jess: Haven't done too much since yesterday afternoon - PR 18 got merged which is great 
    *   Today:
        *   Would like to also sit in on the Composer plugin 
        *   @Tim: Can you share the recordings? 
*   Neil: Got python environment running and ran test fixtures to get an idea of what might be needed server side - did a small PR for test fixtures
    *   Today: 
        *   Researching whether other server-projects in python land exist that we could use to jump-start this project
            *   PyPI
                *   Spec [PEP 458 -- Secure PyPI downloads with signed repository metadata](https://www.python.org/dev/peps/pep-0458/)
                    *   Includes key management processes
                *   Plan [Roadmap update for TUF support · Issue #5247 · pypa/warehouse](https://github.com/pypa/warehouse/issues/5247)
                    *   Notes [TUF in PIP -- implementation notes](https://docs.google.com/document/d/1Xqwoy0z0MyLh9eZHgSftozRB_sxjd1IbkIVtvolVkFI/edit)
                *   Implementation [https://github.com/pypa/warehouse/pull/7488](https://github.com/pypa/warehouse/pull/7488)
                    *   Celery queue/schedules
                    *   Has their own tuf CLI
            *   Notary
                *   [Notary service architecture](https://github.com/theupdateframework/notary/blob/master/docs/service_architecture.md)
                *   [https://github.com/theupdateframework/notary/blob/master/docs/command_reference.md](https://github.com/theupdateframework/notary/blob/master/docs/command_reference.md)
                *   Does not have recent releases
            *   We should just build our own.
        *   Thinking about building a daemon to react to file presence in S3 or other notification to begin signing. 
#### Agenda Sept. 9
Stand up:
*   DTS: Test fixtures are largely working with the python library
    *   Still need to work on the delegation component
    *   Linked in Slack to a Go implementation including the CLI for TUF as well
    *   The interface is 'repository tool' with just about 1 to 1 
    *   Today: 
        *   Continue working on the delegation support for the test fixtures 
            *   This means we may need to review/change how we interact wit the new fixtures
*   Ted & Peter: Working on making classes for the meta data
    *   Created a pull request against Mike's existing PR #18 for 2.1 and 2.3
    *   Made classes for json decoded metadata - using symfony library validator for role and key storage
    *   Today: 
        *   Continue working on the metadata for json decode 
*   Jess: Was reviewing blockers for PR
    *   Implemented change for documentation - has an open PR
    *   Reviewed the PR that Ted made with documentation about relationship to the spec
    *   Today:
        *   Ready now to review PR 18 for consistency and conformity to the workflow
        *   File issues for anything remaining
*   Neil: No real time to spend on the infra implementation today
    *   Have time today to work through it.
*   Lucas: Joining as of today
    *   Just reviewed the changes for coding standards PR - approved and merged
    *   Definitely interested in the Composer discussion 
    *   Keeping up to speed on what's going on
*   Alex: Has been out this week 
    *   Maybe we can schedule something a couple hours from 
*   Mike:
    *   Composer discovery yesterday
        *   Package discovery process also concerned with TUF 
    *   Yesterday: 
        *   Working on line-by-line implementation
    *   Today: 
        *   Continuing with that today
#### Agenda Sept. 8

**Current progress: **

*   Pull requests up through workflow steps 2.2, 2.3 - #18 - needs review by Jess? Might be ready for merge 
    *   We have unit tests but not functional tests for this PR 
    *   Ted has started a branch locally to add functional tests (may need to do by manipulating our fixtures) 
    *   Mike: We should probably bite the bullet and write the Python to generate test fixtures 
        *   Who is Python familiar lately? 
            *   David has used it extensively
*   We need to regenerate test fixtures with the Python API
    *   When we attempted to regenerate fixtures with delegation using the CLI tool there were some issues. 
    *   The CLI tool is pre-release software.
*   Jess: Worked on coding standards things, looked at the documentation PR, will look at PR #18 
*   Considerations for Composer and PHP TUF for autoupdates
    *   Need to be able to do metadata discovery without using HTTPS - should be able to write a plugin that can do this, if it's not supported directly by Composer 2
    *   However, we should be aware that we might be able to do something from a Drupal and Technical perspective that is great, but not necessarily
        *   Can we find someone to pair with David on this? 
            *   We don't necessarily need the client library *done* in order to work on this - and it'd be better to discover this sooner than later.
            *   Mike might be open to trying to work on this. 

**How much time do folks have this sprint, and what are folks working on?**



*   Ted has this full week
    *   Like Mike's idea below about the refactor of json decode
    *   Implement other happy-path steps - don't think we need the delegation fixtures for the immediate next steps. 
*   Mike available for the full contribution days
    *   A few things could do:
        *   Implementing more detailed workflow from spec
        *   Right now all our representations of metadata - json decode, associative array - do a more structured transformation into a class with known typed properties - biggish refactor. ← Jess agrees 
*   Jess available for most of the next three days - committer meeting early on Thursday morning. 
    *   Community and internal autoupdates meetings 
    *   Security release wrangling for next week - but can mostly leave that for Friday
    *   Focus: 
        *   Wanted to reread the spec fully again
        *   In addition to merging step 2, we're also still missing a couple bits of step 1 
            *   Need to make decision about where to produce errors - checker itself should throw exception, decide how to do exception handling 
*   David fully available for this project, other than for about three hours here and there. 
    *   Very flexible about what to dive into
        *   Python work on test fixtures for TUF
        *   Could also work on bootloader concepts
            *   Per Ted: If we do this, lets include Alex 
                *   Alex does have a few meetings that might take half time but could rejoin later in the afternoon
        *   Need to verify Composer 2 support for metadata discovery in a non-https manner, either natively or via a new plugin
*   Neil available roughly half-time - definitely feeling the catch up from holiday weekend already today - hopefully more time tomorrow and thursday
    *   Main thing to do - start thinking about transforming the server-side diagram into actual server side services. 
*   Tim availability not totally clear - getting caught up after a week of vacation
    *   Will try to be available to listen in as much as possible and take notes on progress
    *   Will likely publish the collaboration blog shortly
    *   Will work with Neil on scope of the server-side work. 
*   Peter trying to carve out time in the next couple afternoons
    *   Did get too much in the first pass
    *   Just interested in moving things forward on the client implementation in php
    *   Mike - may go off in another direction by envisioning the composer integration side - 
        *   That leaves a lot of the other phptuf client work: 
            *   Draft PR #28 - Workflow Step 3 Work in progress
                *   TUF spec: [https://github.com/theupdateframework/specification/blob/draft/tuf-spec.md#5-detailed-workflows](https://github.com/theupdateframework/specification/blob/draft/tuf-spec.md#5-detailed-workflows)
            *   Doing lots of stuff with associative arrays - we're json decoding all into associative arrays - so make those classes with known types and structure and stuff. 


## Sprint 1: August 3-7, 2020 ##

### Recap

### Discussion session recordings

### Meeting minutes
* David Strauss's original PHP-TUF document: https://docs.google.com/document/d/1Kbe_0wtvD6DN2KbPB3sXmfN6KAXen6MJJtvuDfDRAYs/edit#heading=h.29ccxp82o0qz 

#### Composer project
* They are primarily focused on the work on Composer 2 itself, they'd like to see where we as a collective group of PHP projects go with this
However, the framework for Composer is being built to be extensible - Lucas Hedding has been doing proof of concept work for Drupal 9 and Composer 2, and has managed to get in some features that will support signing as a Composer plugin. 

#### Considerations by Project
* **Typo3** - We are not requiring people to use Composer, so there are naturally lots of extensions and things to be considered with TUF that aren't Composer-based workflows
* **Joomla** - Similar, we also both Composer and non-Composer based users
* **Drupal** - We're in the same place, with a long tail of users with non-Composer installs -- however we are trying to align: 
Filesystem for both Composer and Non-Composer installs is the same i.e: Drupal tar.gz's are 'Composer ready' - but not Composer required necessarily

#### Project vs. Product
* Our definition of project is: a code base you might assemble, install, and then stage and deploy an artifact (Framework being extended) 
* Our definition of product is: an artifact you download, install, and maybe add add-ons to. (Out of the box software) 

* PHP-TUF should be totally agnostic to distribution method (non-Composer/Composer, whatever) 
* We all have users that need extensions/plugins 
* We all have multiple distribution methods zip/tar.gz/composer
* We all have users with different levels of technical sophistication and different technical environments
* We likely all need to accomplish our signing and trust verification on the Build infrastructure for our respective projects and the products we output for distribution. 
#### How does this align with the strategy the projects represented here?
* For Typo3 - this very much matches the way we build our projects - what's most important to us is collaboration on the signing/verification tools, and then we can work on the actual build infrastructure. 
* For Joomla - I would agree that the architecture makes sense for our core packages for sure - however for third party extensions it is tricky - our 3rd party ecosystem consists of submitted extensions on third party hosting that aren't hosted/built directly by Joomla project. 
* When we do implement secure signing, we do intend to centralize it on Joomla's build infra, rather than making developers responsible for it. 

#### Some considerations from the early experiments in Drupal space:
* Our early implementation requires resigning all artifacts with the intermediate keys when they are renewed - in the Drupal space it takes about 3 or 4 days to resign everything right now. 
* TUF would allow renewal of the trust without resigning. 

#### So if we are all aligned - how do we propose to collaborate? 
Two or three separate pieces that can happen independently: 
##### First - TUF Build Libraries
* Productizing the build infrastructure pieces. Can we generalize this into an opinionated set of tools that would support this build infrastructure?
   * i.e: Set up a yubikey or other trusted key
* Here are the signing and verification libraries - here are how they use this. 
* The payloads might be small enough to use simple queuing (right now Drupal)
* What would the deliverable be?
   * Almost a cloud appliance? TUF appliance? 
   * Reuse a lot of Drupal work 
   * For Typo3 - it would make sense to start with an outline of all the build process items, and what tech is involved - see where the TUF signing/verification would fit into the stack. 
   * For Joomla - 
Who do we need?
* Drupal folks who are knowledgable about our early build process
   * https://git.drupalcode.org/project/infrastructure/-/tree/master/signing
* Typo 3 and Joomla people who are knowledgable about their respective build processes. 
* Sprint time: 3 day window


##### Second - PHP TUF Library
* On the client side, we need at minimum a PHP library that has verification 
* We don't necessarily need our own implementation of signing itself, as there are really good reference implementations available now (Python primarily) 
* PHP-signify got out the door because we used the bsd-signify command line implementation to build a bunch of test fixtures that we built the php-signify library.
* To get the TUF verification PHP library - use the Python library to build test fixtures to develop PHP TUF verification against. 
* We need a sample public key and sample artifacts that we'd verify against. 
* We also need to spoof a date, so the text fixtures don't expire
    * (PHP signify has models for this)
TO DO: 
* Look at minimum version support 
* Make sure we have people from each project who can identify all the constraints. 
* PHP Signify supports ^5.3 || ^7.0: https://github.com/drupal/php-signify/
* Deliverable:
* PHP TUF library
* Sprint time: 3 day window 


##### Third
* It's one thing to be able to validate arbitrary files over http using the php library, it's another way to understand how to manage it in the context of Composer 
* Composer is not doing any packages, it is only packaging meta-data, but all it's doing is linking to the packages on the large platforms (GitHub, Bitbucket, GitLab, example package meta-data) 
* Just uses the archive available - just need a tag. 
* We might be able to do something like a GitHub action and store as a build asset 
* Phase ¾ type things - we could do later. 
* If you'd want your project to be signed, you'd need to include meta data that would trigger a signing process. 
* Where would we choose to centralize the chain of trust? Or decentralize to individual developers? 
* Could imagine a world where packagist signs GitHub tarballs? But it could have risks are rebuilding?
* Best of all worlds would be to get Packagist itself signing the meta data - if that's possible it's easy to trust the meta data. 
* Composer integration
* Creating the Composer 2 plugin. PoC showing how to intercept the download and validate it at https://github.com/heddn/php-signify-composer-integration

### Action items:
* Send out 2 Doodle polls - one for each sprint categories
    * Send out architecture presentation about the build/signing process
    * Key rotation documentation for Drupal: https://git.drupalcode.org/project/infrastructure/-/tree/master/signing
        * TUF provides some alternatives - supports expire previous key through rotation, so you can do less frequent rotation. 
        * TUF could allow N of M signing (you need 2 out of 5 official signers to sign new intermediates) as an alternative or supplement to hardware keys.
    * Presentation on Drupal.org infrastructure support for automatic updates: [Automatic Updates for Drupal](https://docs.google.com/presentation/d/1aCldFTWcVBvfJfkBEFv9tnb8DbHzCwVSnrmfjQjZCyE/edit?usp=sharing)

