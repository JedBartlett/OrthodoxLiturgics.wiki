# Introduction

Orthodox services use a lot of common hymns and refrains (such as "Lord Have Mercy" responses) in many different services.

This project aims to produce a structured repository of all possibilities for a given hymn, stored herein as lilypond or TeX code.

These hymns are then set as etchings within various LaTeX service books.
The idea is that branches of this repository can be made to allow different phrasing or variations on the music in a centralized place,
and hopefully facilitate an organic evolution and discussion about the best ways to set particular hymns,
and consolidate preferences into a conciliar set of music that is easily used by many people.


# Layout Plan
The layout plan is relatively simple.
Music or texts that are particular to a given service will be placed within a folder
for that service.
The "Common" folder is reserved for items like the creed, Lord's prayer and trisagion hymns that are used in nearly all services.

The layout of the repository should look something like the following:

<pre>
/
|--/Documentation/
|
|--/MusicTexts/
|  |--/1_Vespers/
|  |--/2_Compline/
|  |--/3_MidnightOffice/
|  |--/4_Orthros/
|  |--/5_FirstHour/
|  |--/6_ThirdHour/
|  |--/7_SixthHour/
|  |--/8_NinthHour/
|  |--/Common/
|  |--/Liturgy/
|  |--/Menaion/
|  |--/Octoechos/
|  |--/Z_Responses/
|
|--/Styles/
</pre>
  

The root of the repository folder holds a .tex document for each service

The /Styles/ folder is meant for various .sty files,
used to define the look and feel of the .tex documents.

Each of the above /MusicText/ sub folders will have their own layout,
as described in the linked pages below:

[Liturgy Layout](https://github.com/JedBartlett/OrthodoxLiturgics/wiki/Liturgy-Layout)

# Development Tools
LaTeX and Lillypond are used to create etchings of the music and typeset the the text and etched music.
Information about how to get set up to compile the services can be found on the [Development Environment] (https://github.com/JedBartlett/OrthodoxLiturgics/wiki/Development-Environment) wiki.