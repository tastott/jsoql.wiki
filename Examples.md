# The usual SQL stuff
##[Select *](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20*%20%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0A&executeNow=true)

##[Order by](http://tastott.github.io/jsoql/#/home?queryText=SELECT%20TOP%203%0A%20%20%20%20name,%0A%20%20%20%20dateOfBirth%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AORDER%20BY%0A%20%20%20%20dateOfBirth&executeNow=true)

##[Where](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20*%20%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AWHERE%0A%20%20%20%20gender%20%3D%20'female'%0A&executeNow=true)

##[Group by](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20gender,%0A%20%20%20%20COUNT()%20AS%20count%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AGROUP%20BY%0A%20%20%20%20gender&executeNow=true)

##[Case](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20CASE%0A%20%20%20%20%20%20%20%20WHEN%20gender%20%3D%20'male'%20AND%20DATEPART('year',%20dateOfBirth)%20%3C%201997%20THEN%20'man'%0A%20%20%20%20%20%20%20%20WHEN%20gender%20%3D%20'male'%20THEN%20'boy'%0A%20%20%20%20%20%20%20%20WHEN%20DATEPART('year',%20dateOfBirth)%20%3C%201997%20THEN%20'woman'%0A%20%20%20%20%20%20%20%20ELSE%20'girl'%0A%20%20%20%20END%20AS%20category%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Inner join](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20person.name,%0A%20%20%20%20post.date,%0A%20%20%20%20post.post%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%20AS%20person%0A%20%20%20%20JOIN%20'http:%2F%2F~%2FData%2Fposts.json'%20AS%20post%20ON%20person.id%20%3D%20post.personId%0A&executeNow=true)

##[Outer join](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20person.name,%0A%20%20%20%20post.date,%0A%20%20%20%20post.post%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople-small.json'%20AS%20person%0A%20%20%20%20RIGHT%20JOIN%20'http:%2F%2F~%2FData%2Fposts.json'%20AS%20post%20ON%20person.id%20%3D%20post.personId%0A&executeNow=true)

##[Cross join](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20person.name,%0A%20%20%20%20post.date,%0A%20%20%20%20post.post%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople-small.json'%20AS%20person%0A%20%20%20%20CROSS%20JOIN%20'http:%2F%2F~%2FData%2Fposts.json'%20AS%20post&executeNow=true)

##[Sub-query in From clause](http://tastott.github.io/jsoql/#/home?queryText=SELECT%20%0A%20%20%20%20name,%0A%20%20%20%20age%0AFROM%0A(%0A%20%20%20%20SELECT%0A%20%20%20%20%20%20%20%20*,%0A%20%20%20%20%20%20%20%202015%20-%20DATEPART('year',%20dateOfBirth)%20AS%20age%0A%20%20%20%20FROM%20%0A%20%20%20%20%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0A)&executeNow=true)

##[Union](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20'human'%20AS%20species%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AUNION%0ASELECT%0A%20%20%20%20pet.name,%0A%20%20%20%20pet.species%0AFROM%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%20AS%20person%0A%20%20%20%20OVER%20person.pets%20AS%20pet%0A&executeNow=true)

# JSON stuff
##[Nested properties](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20contact.email%20AS%20email%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Array accessor](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20pets%5B0%5D%20AS%20favouritePet%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Deep equals](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20*%20%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AWHERE%0A%20%20%20%20contact%20%3D%20%7B%0A%20%20%20%20%20%20%20%20email:%20%22ethelhubbard@zytrax.com%22,%0A%20%20%20%20%20%20%20%20phone:%20%22%2B1%20(818)%20429-2665%22,%0A%20%20%20%20%20%20%20%20address:%20%22655%20Monaco%20Place,%20Limestone,%20Wisconsin,%205844%22%0A%20%20%20%20%7D%0A&executeNow=true)

##[Projection](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20date:%20dateOfBirth,%0A%20%20%20%20%20%20%20%20address:%20placeOfBirth.address,%0A%20%20%20%20%20%20%20%20latitude:%20placeOfBirth.latitude,%0A%20%20%20%20%20%20%20%20longitude:%20placeOfBirth.longitude%0A%20%20%20%20%7D%20AS%20birthDetails%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Enumerate array property](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20pet.*,%0A%20%20%20%20person.name%20AS%20owner%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%20AS%20person%0A%20%20%20%20OVER%20person.pets%20AS%20pet&executeNow=true)

##[Select sub-query over array property](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20(%0A%20%20%20%20%20%20%20%20SELECT%0A%20%20%20%20%20%20%20%20%20%20%20%20*,%0A%20%20%20%20%20%20%20%20%20%20%20%20name%20%2B%20'%20the%20'%20%2B%20species%20AS%20description%0A%20%20%20%20%20%20%20%20FROM%0A%20%20%20%20%20%20%20%20%20%20%20%20pets%0A%20%20%20%20)%20AS%20pets%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Select aggregated sub-query over array property](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20(SELECT%20COUNT()%20FROM%20pets)%20AS%20numberOfPets%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Select whole row value](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20Name,%0A%20%20%20%20(SELECT%20MAX($)%20FROM%20LuckyNumbers)%20AS%20HighestLuckyNumber%0AFROM%20%0A%20%20%20%20%5B%0A%20%20%20%20%20%20%20%20%7B%22Name%22:%20%22Jim%22,%20%22LuckyNumbers%22:%20%5B7,21%5D%20%7D,%0A%20%20%20%20%20%20%20%20%7B%22Name%22:%20%22Jane%22,%20%22LuckyNumbers%22:%20%5B42,%20666%5D%20%7D%0A%20%20%20%20%5D%0A&executeNow=true)

##[Promote column to row value](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20(SELECT%20PROMOTE%20name%20%2B%20'%20the%20'%20%2B%20species%20FROM%20pets)%20AS%20pets%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0A&executeNow=true)

##[Group with items()](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20gender,%0A%20%20%20%20ITEMS()%20AS%20people,%0A%20%20%20%20(SELECT%20name%20FROM%20ITEMS())%20AS%20names%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%0AGROUP%20BY%0A%20%20%20%20gender%0A&executeNow=true)

##[Select from inline JSON](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20genders.title%20%2B%20%22%20%22%20%2B%20people.name%20AS%20name%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'%20AS%20people%0A%20%20%20%20JOIN%20%5B%0A%20%20%20%20%20%20%20%20%7B%20%22gender%22:%20%22male%22,%20%22title%22:%20%22Mr.%22%20%7D,%0A%20%20%20%20%20%20%20%20%7B%20%22gender%22:%20%22female%22,%20%22title%22:%20%22Ms.%22%20%7D%0A%20%20%20%20%5D%20AS%20genders%20ON%20people.gender%20%3D%20genders.gender&executeNow=true)

# Functions
##[Datepart()](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20DATEPART('year',%20dateOfBirth)%20AS%20yearOfBirth,%0A%20%20%20%20DATEPART('month',%20dateOfBirth)%20AS%20monthOfBirth%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)

##[Regexmatch()](http://tastott.github.io/jsoql/#/home?queryText=SELECT%0A%20%20%20%20name,%0A%20%20%20%20REGEXMATCH(placeOfBirth.address,%20'%5B%5E,%5D%2B(%3F%3D,%20%5B0-9%5D%2B$)')%20AS%20birthState%0AFROM%20%0A%20%20%20%20'http:%2F%2F~%2FData%2Fpeople.json'&executeNow=true)