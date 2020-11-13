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
    * TBD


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

