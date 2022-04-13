# The Matrix: connecting and re-using digital records and archives of archaeological investigations

Welcome to the matrix wiki!

This project will investigate how digital data from archaeological excavations can be made more useful and beneficial to a range of users and audiences. It will produce a plan and methods to get such data more consistently recorded, analysed, disseminated and archived in a way that is Findable, Accessible, Interoperable and Re-useable ([FAIR](https://www.force11.org/group/fairgroup/fairprinciples)).

## Phaser - prototype Grouping and Phasing software tool - <img src="https://github.com/stratigraphic/matrix/blob/gh-pages/images/phaser-spacedout-logo.png" alt="Phaser logo" width="200"/> 
The Prototype _**is not intended currently to be a fully functioning**_ Matrix recording and Stratigraphic Phasing analysis and archiving tool.  It would need more development and administrative support work to make it available for widespread use e.g. as Open and FAIR software through an online tool with suitable registration for an archaeological community of users, e.g. more like the OASIS system, for instance.

The Prototype _**is designed to enable demonstration**_ and an overview of what we have developed so far in the Matrix project and particularly to elicit feedback from the archaeological community on what such an online tool might need to do to encourage archaeologists involved in Post-excavation analysis want to use it – and support it’s improvement and sustainability through its development life-cycle.

Please note that in the current prototype stage _**it is not recommended to try loading a CSV file with more than around 500 individual context records**_. Depending upon feedback on this initial development, the software could be further developed to enable larger numbers of records, but this would require more time spent in the second half of the Matrix project on testing and resolving scalability issues. 

The prototype is currently available from the following web link: [https://stratigraphic.github.io/phaser-app/](https://stratigraphic.github.io/phaser-app/)

An example test data set is available also here: [https://raw.githubusercontent.com/stratigraphic/matrix/main/CTD2021-Test-Data/CTD2021-phaser-20210504114322-with-Dating-test-data.json](https://raw.githubusercontent.com/stratigraphic/matrix/main/CTD2021-Test-Data/CTD2021-phaser-20210504114322-with-Dating-test-data.json) 

Here is a short video clip explaining how to Import a CSV file into Phaser software 
<video width="320" height="240" controls>
  <source type="video/mp4" src="https://github.com/stratigraphic/matrix/blob/gh-pages/images/Importing_CSV_file_example5.mp4?raw=true">
</video>

Or make your own .CSV file data set using the following 5 key fields with the matching field name headings.
CSV column heading names need to be exactly as spelt below:
* siteCode
* contextNo
* contextType
* stratRelationship
* relatedContextNo

![Archaeologist Recording](https://github.com/stratigraphic/matrix/blob/gh-pages/images/Archaeologist_Recording_KM.jpg)