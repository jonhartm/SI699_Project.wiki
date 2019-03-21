## Raw Data Features & Preliminary Feature Engineering
The first set of features we looked at were just the indicators straight from the dataset. All but two of the 44 variables were categorical - those were the total price of the requested resources and the number of students affected. From a literature review of a similar project based on Kiva, we identified log(total_price) as a significant variable. The remainder we subjected to a Chi-squared test to pick out which variables had the greatest bearing on the outcome of the proposal. In order of descending importance:
* log(total price of the resources)
* if the school is in an urban school district
* the honorific of the teacher making the request (Mrs/Mr)
* if the teacher indicated their status as a "Teach for America" educator
* Month the proposal was submitted (June/July/August/September and December/January are the most likely months)
* Poverty level of the school (High/Highest poverty)
* Resource Type (Books/Supplies)
* Content Area (Music/Environmental Science/Math/Literacy/Language)

## Geospatial Features
The dataset included a Latitude/Longitude for each school, so we were able to leverage GeoPandas to do some geographical analysis. The data is split approximately 60/30/10 Urban/Suburban/Rural, and a quick plot of every data point shows that it more or less follows the population density of the US. 

{{IMG}}

Some other plots indicated that there was some regional variation within the projects - completion rates vary from state to state, as do the median price and the kinds of resource requests made.

{{IMG}}

{{IMG}}

{{IMG}}

From this we were able to identify the region a school is located in as a fairly significant feature - specifically projects for schools which were located in the Northeast are more likely to be funded than the average, and projects from schools in the south were less likely to be funded.

## Text Analysis
The dataset also contained the text of the essays for the majority of the projects. We applied Latent Dirichlet analysis to identify 12 distinct topics from the text of these essays. The top 20 most significant terms in these topics are: 

1. kid,famili,commun,go,us,know,life,there,team,parent,just,been,food,program,if,money,wa,over,thing,first
1. scienc,hand,life,understand,interest,explor,novel,magazin,text,studi,around,topic,engag,knowledg,real,own,inform,discuss,anim,unit
1. math,game,hand,fun,center,concept,play,practic,engag,build,manipul,understand,number,kindergarten,while,small,learner,mathemat,explor,develop
1. comput,access,research,program,scienc,tablet,present,laptop,engag,tool,lesson,lab,video,futur,interact,chromebook,projector,share,prepar,internet
1. suppli,paper,pencil,printer,print,success,color,colleg,test,basic,calcul,if,math,complet,board,marker,hard,without,copi,notebook
1. stori,write,pictur,camera,share,listen,own,record,commun,video,digit,hear,author,could,photo,charact,great,parent,word,voic
1. art,creativ,paint,artist,cultur,suppli,color,draw,languag,commun,own,histori,design,express,explor,paper,divers,show,imagin,inspir
1. write,word,organ,kindergarten,letter,center,first,keep,small,place,practic,suppli,dure,own,writer,board,independ,know,learner,us
1. reader,librari,languag,english,listen,interest,literaci,learner,first,comprehens,access,independ,success,vocabulari,struggl,enjoy,text,improv,fluenci,build
1. sit,move,chair,comfort,while,rug,seat,physic,place,carpet,desk,space,dure,ball,play,focu,environ,movement,tabl,room
1. commun,special,disabl,social,academ,success,support,behavior,challeng,posit,autism,bulli,feel,emot,environ,life,sensori,develop,goal,peer
1. music,ipad,instrument,play,app,program,perform,band,comput,song,headphon,sound,there,practic,ipad_mini,sing,access,drum,us,kid

Chi-squared testing of the dominant topic of each essay indicates that essays associated with Topics 2 and 7 are most likely to receive full funding, whereas Topics 10, 6, and 4 were all associated with lower levels of funding.