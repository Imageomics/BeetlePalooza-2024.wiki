# Project subgroups

_Please document your subgroup(s) here, following the template._

## Subgroup \<NUMBER\>: _\<SUBGROUP TITLE\>_

_Short description of the rationale and objective for your subgroup. You can include links to supplementary documentation that already exists._

* Goal: _A succinct statement of what the group aims to accomplish_
* Members:  
    - \<GROUP MEMBER1\>
    - \<GROUP MEMBER2\>
    - etc

_Document and/or link outcomes or results here when accomplished._

## Subgroup 1: Bucket of Bugs to BioClip


Goal:
We want A tool that lets us take photographic collections of individual Wild insects And be able to iteratively pass them through something like bioclip in order to rapidly id And refine IDs of insects taxonomically. 

Ideally the program also runs offline as it will be used by field text gathering data and places where internet might not be great.


Members:
Andy
Matt
Ernie
(Elizabeth)

## Subgroup 2: SDMs using AI-generated species data
*Goal:
We are interested to develop a Species distribution models (SDMs) using AI-generated species occurrence data and predicted the suitable habitats of sentinel taxa (beetle spp.) under various climate scenarios.

*Methods: There is two steps process to accomplish our research goal. 

-First step involves the identification of beetle specimens and getting species location of each identified Indvidual using computer vision techniques. 

-Second step involves the create the SDMs models of beetle species using species occurrence data derived from computer vision techniques and associated climate data.

* Members:  
    - Khum Thapa-Magar, INSTARR, CU, Boulder
    - Sarwan Ali, Georgia State University
    - Hsunyi Hsieh, Michigan State University
    -feel free join if anyone would like to


## Subgroup 3: Beetle ID and Ten Simple Rules

Goal: We want to see how far taxonomically BioClip can get in identifying individual NEON beetles. 

- Run BioClip; 
 run 1 - run on segmented images 
 run 2 - run on unsegemented images
 compare

- open classification versus list of known taxa

- Hilmar: 

run 1 -  Bioclip on 6 known images individually per bar code (08984) and (08914);

taxonomists' assessment - in one case, runs convened to same tribe (a group of subgenera) for 08914; not 08984;

run 2 - to level of rank 'biochip predict --rank genus [range of images]
  outcome - tribes not correct

Evan = going from subfamily to tribe - this is a huge leap

Evan = Can we train Bioclip to get to assess each image and stop at the tribe level?

Imagining in-person tech workflow 
(Laura and Evan agree, it be a time-saving improvement)
  AI sort to tribe, then human tech can work on identification lower than tribe
  that would help eliminate a lot to be able to get to tribe (keys would be needed)

Samples are from Wisconsin - same domain, 2 different locations (UNDE, STEI)

Laura provided a file w/ all species found within Domain D5 - 
every unique species ID returned has been included in the list

^ list to be used in BioClip to limit identification to that domain-specific list



Members: Sydne Record, Isabelle Betancourt, Evan Waite, Laura Nagel, Kim Landsbergen, Hilmar Lapp, Elizabeth Campolongo



## Subgroup 4: Environmental AI Modeling Confidence

## Subgroup 5: Easy Traits with ML

Members: Isadora Fluck, Michelle Ramirez, Jennifer Girón, S M Rayeed, Ekaterina Nepovinnykh, Dhanyapriya Somasundaram, Hojin Yoo, Sydne Record

Goal: automate trait measurements from images

Workflow: 
577 images of the beetles + code (phyton + R):

Code:
Input: image with multiple individuals
Output: a data table with columns:
- pictureID (that is linked to speciesID, plotID, siteID, etc);
- individualID (that can be linked to the individual images);
- elythra area;
- elythra width;
- elythra length;


## Subgroup 6: Gaps in Current Models and What Actually Matters

Members: Nathan, Blair, Alec, Parkash

Goals: 
- Identify where and why current CV models misidentify beetle species.