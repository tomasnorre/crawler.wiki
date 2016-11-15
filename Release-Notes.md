## Unreleased
The current development version is 5.2.0-dev

## Crawler 5.1.0
Crawler 5.1.0 was released on November 15th, 2016.

### Changes
    2016-11-08  28961a0  [FEATURE] Remove assignment of queue items to process if process gets killed by cleanup hook
    2016-11-13  4d82941  [FEATURE] Adjust namespace of ProcessCleanupTask (#138)
    2016-11-08  714a222  [CLEANUP] Streamline ext_emconf.php and ext_localconf.php
    2016-11-04  c60a944  [TASK] Convert locallang_db.xml to xlf Resolves #134
    2016-09-21  bd9b25b  [TASK] Auto detect TypoScript Template
    2016-09-10  273b69b  Moving hooks to Classes/Hooks and create utilities for Hooks and Scheduler tasks
    2016-09-08  ae283c2  [TASK] Move "scheduler"-classes into "Classes/Tasks"
    2016-09-16  2a43a0a  [TASK] Set version to 5.0.10-dev


## Crawler 5.0.9
Crawler 5.0.9 was released on September 16th, 2016.

### Changes
    2016-09-16  35db658  [RELEASE] Release of crawler 5.0.9
    2016-09-16  650b1de  [BUGFIX] Switch to PHP 5.3 compatible array syntax
    2016-09-16  59f2324  [TASK] Set version to 5.0.9-dev

## Crawler 5.0.8
Crawler 5.0.8 was released on September 16th, 2016.

### Changes
    2016-09-16  3cf9827  [RELEASE] Release of crawler 5.0.8
    2016-09-16  b75c8fa  [FEATURE] Emit signals before/after a queue item is processed
    2016-09-08  3cb78df  [TASK] Update README.md
    2016-07-25  046687f  [TASK] Add scheduler task for process cleanup hook
    2016-09-06  85e3a15  [TASK] Set version to 5.0.8-dev

## Crawler 5.0.7
Crawler 5.0.7 was released on September 6th, 2016.

### Changes
    2016-09-06  782203b  [RELEASE] Release of crawler 5.0.7
    2016-09-06  85f66be  [FEATURE] Adjust autoload configuration for TYPO3 7+ (#117)
    2016-09-06  af1c390  [TASK] Update exception for "no typoscript template found" (#114)
    2016-08-29  ab680b1  remove deprecated API call (#112)
    2016-08-26  06341c9  [TASK] Adjust composer psr-4 autoloading - fixes issue #115
    2016-08-22  0cc94a8  [TASK] Set version to 5.0.7-dev

## Crawler 5.0.6
Crawler 5.0.6 was released on August 22nd, 2016.

### Changes
    2016-08-22  553d2c0  [RELEASE] Release of crawler 5.0.6
    2016-08-22  d356490  Revert "Merge pull request #104 from AOEpeople/feature/remove-curl"
    2016-08-15  70dcf0a  #107 Fixes deprecated notices (#108)
    2016-08-15  bba5082  [TASK] Set version to 5.0.6-dev

## Crawler 5.0.5
Crawler 5.0.5 was released on August 15th, 2016.

### Changes
    2016-08-15  eb8c67a  [RELEASE] Release of crawler 5.0.5
    2016-07-21  bfc23a1  [FEATURE] Remove option to request pages by HTTP/HTTPS
    2016-07-21  9d81c7d  [FEATURE] Remove option to follow redirects
    2016-07-19  fd2c9e0  [FEATURE] Introduce backend utility class to clean up ext_tables.php
    2016-07-19  9417ff5  [TASK] Remove obsolete validator class (#101)
    2016-07-19  dacb06d  [BUGFIX] Remove dependency for workspaces (#97)
    2016-07-12  65bff6f  replace deprecated function call in TCA file, add renderType for select fields (#96)
    2016-06-28  43b353a  [BUGFIX] Crawler context menu throws fatal error
    2016-03-17  e574a3a  [TASK] Deleting old tx_crawler_processes entries ends up in slow query
    2016-03-24  900f53a  [BUGFIX] Fix broken displayCond
    2016-03-24  2957404  Revert "[TASK] Re-enable Workspace after Core Issue #70052 fixed"
    2016-03-23  8a15cb6  [TASK] Missing "hide"/"disable" field in the configuration record form
    2016-03-10  995b96f  [TASK] config.absRefPrefix not respected by tx_crawler_lib::getFrontendBasePath()
    2016-03-18  8046f87  [TASK] Set version to 5.0.5-dev
    2016-03-17  485625f  [TASK] Remove "Add Process"-button when no more queue-item can be assigned

## Crawler 5.0.4
Crawler 5.0.4 was released on March 18th, 2016.

### Changes
    2016-03-18  6732258  [RELEASE] Release of crawler 5.0.4
    2016-03-17  97d249c  [TASK] Replace deprecated parameter
    2016-03-18  206ae2c  Revert "[TASK] config.absRefPrefix not respected by tx_crawler_lib::getFrontendBasePath()"
    2016-03-16  9d9fe40  [TASK] Re-enable Workspace after Core Issue #70052 fixed
    2016-03-16  c7c0275  Improve configuration record documentation
    2016-03-10  6eebd0e  [TASK] config.absRefPrefix not respected by tx_crawler_lib::getFrontendBasePath()
    2016-03-10  ca3321a  [TASK] Add Travis Config for both TYPO3 6 and 7LTS
    2016-03-14  2b628e2  [TASK] Remove deprecated call of GeneralUtility::loadTCA()
    2016-03-10  77a7888  [TASK] Set version to 5.0.4-dev

## Crawler 5.0.3
Crawler 5.0.3 was released on March 10th, 2016.

### Changes
    2016-03-10  3456403  [RELEASE] Release of crawler 5.0.3
    2016-02-16  f2ac727  [TASK] Split Unit and Functional tests
    2016-02-15  ddf5b48  Update .travis.yml
    2016-02-15  936de0d  Renamed tests -> Tests
    2016-02-15  6ea69ae  [TASK] Update Travis script to be prepared for TYPO3 7 LTS compatibility update later
    2016-02-12  fb4e428  [TASK] Update Documentation
    2016-02-02  c4953fb  [TASK] #86620 Add refresh hooks so that the refresh button also removes orphan and old processes.
    2016-01-28  394e3b4  [BUGFIX] Links on refresh icon/queue id do not work in TYPO3 7.6
    2016-01-27  bc22df8  Set version to 5.0.2-dev
    2016-01-26  74cbff8  [FIX] Fixed to ensure traversable else return