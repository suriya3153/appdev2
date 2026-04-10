# Extracted Questions from PDFs

**Total PDF files processed:** 5

**Extraction method:** EasyOCR with PyMuPDF (layout-aware)

**Generated:** 2026-04-10 08:13:24



################################################################################
# FILE: AppDev2 (1).pdf
################################################################################


============================================================
--- PAGE 1 ---

Change Background Color Change Theme No
No
Help Button No
Show Reports No
Show Progress Bar : No
Group I
Group Number :
Group Id : 64065313875
Group Maximum Duration
Group Minimum Duration 90
Show Attended Group? No
Edit Attended Group? : No
Break time
Group Marks 632
Is this Group for Examiner? : Examiner permission No
Cant View
Show Progress Bar? Revisit allowed for group Instructions? No
Yes
Maximum Instruction Time
Minimum Instruction Time
Group Time In Minutes
Navigate To Group Summary From Last Question? No
Disable Submit Button During Assessment? No
Section Selection Time?
No of Optional sections to be attempted
AppDevz

--- PAGE 2 ---

Section Id 64065339794
Section Number :
Section type : Mandatory or Optional : Online
Mandatory
Number of Questions 17
Number of Questions to be attempted Section Marks 17
50
Display Number Panel Yes
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
64065384922 Sub-Section Id
Question Shuffling Allowed Is Section Default? No
null



============================================================
Question Number 1
1

============================================================
 Question Id 640653588501 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 0
Question Label Multiple Choice Question
THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL : MODERN APPLICATION DEVELOPMENT II (COMPUTER BASED EXAM)
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT, PLS CHECK THE SECTION AT THE TOP FOR THE SUBJECTS REGISTERED BY YOU)
Options

--- PAGE 3 ---

6406531962991 . YES
6406531962992. *NO
Sub-Section Number 2
64065384923 Sub-Section Id
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 2
2

============================================================
 Question Id 640653588502 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question

--- PAGE 4 ---

Consider the below javascript program_ function data (d) return new Promise ( (res) 3> { settimeout ( () => res('Your Data' ) , d 4 1000) H)
function delta (d) return ew Promise ( (res) { if (d > 3) settimeout ( () 5> res ( 'delta') , d 1 500) } else
return res ( 'delta')
async function getData (d) const start Date now () const delta = await delta (d) const data 5 await data (d) const end Date.now ( ) const timeDifference = end start
IgetData (4)
What will be the approximate value of the variable "timeDifference"?
Options
6406531962993. * Less than 4000
6406531962994. * Is equal to 4000
Greater than or equal to 6000 6406531962995.
6406531962996. X None of these



============================================================
Question Number 3
3

============================================================
 Question Id 640653588505 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0

--- PAGE 5 ---

Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue application with javascript file "appjs" and markup file "index html".
app-js:
const Teams template: <o1>li V-fora'team in teams' > { {team name} }</lixklo1> data () { return { teams: [ { name : India' points: 827 }, name: Australia' points: 820 } , 1
} ,
const Rankings { template: Zol>li V-for= team in sortedTeams  {{team-name} }</lix</01> data () { return Teams data () } , computed: sortedTeams ( ) { return this-teams sort ( (teaml, team2) > { return teaml-points teamz.points 1 / Statement 1 }) } , } ,
new VueRouter ( { const router
routes: [ { path: '7' component: Teams } , { path: Tranking component : Rankings }, 1
new Vue ( { el: #app template: router,
Kdiv> Krouter-view 1 > <ldiv>
indexhtml:
div id"app" Tdiv>
Suppose the application is running on "http Illocalhost- 8080" If the developer wants to display the teams in descending order with respect to the points of team, for the URL httpIlocalhost 8080/#ranking" What should be the value of return statement in sortedTeams" computed property (Marked by statement1)?
Options
6406531963005. * team1 points team2 points

--- PAGE 6 ---

6406531963006. team2 points team1 points
6406531963007. team1 > team2
6406531963008. *team2 < team1



============================================================
Question Number 4
4

============================================================
 Question Id 640653588506 Question Type : MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 3
Question Label Multiple Choice Question

--- PAGE 7 ---

Consider the following Vue application with javascript file "appyjs and markup file "index.html" . index html:
body <div id-"app" xldiv> k/body
app js:
(const Category template: <div { {Sroute.params.name} } <router-View></router-view></div>
const Error = {
template: <div <slot> Page Not Found < /slotxkldiv>
const Product =
template: <div> div V-if-'filteredProducts.length > 0'> <div V-for 'product in filteredProducts' > Name: {{product.name}} , Price: {{product.price}} 4div> 4ldiv>
<Error V-else> No {{keyword} } Found <Error> <div>
data() {
return {
keyword: this.Sroute-params .name, products: [ { category: 'Mobile' name: Samsung price: '10E' },

--- PAGE 8 ---

Apple price: 50K' }, name : Lenovo price: 70K' }, {category: Mobile { category: 'Laptop 1, name
computed: filteredProducts () { return this.products.filter ( (product) product.category-toLowerCase () this.keyword.toLowerCase ()
}, },
conponents: {
Error,
1,
new VueRouter ( { const router
routes: [
path: 'Icategory/ :name component: Category, children: [{ path: 'product' component : Product }1, }, {path: 11! component: Error }, 1,
new Vue ( {
el: '#app' template: <divx<router-view 1xldiv>' router,
Suppose the application is running on "http Ilocalhost 8080" What will be rendered by the browser for the URL 'http Illocalhost 8080/0?
Options
Page Not Found
6406531963009.
laptop Name: Lenovo. Price- 70K 6406531963010. X

--- PAGE 9 ---

desktop 6406531963011. X No desktop Found
mobile Name: Samsung, Price: 1OK Name: Apple, Price: S0K 6406531963012. X



============================================================
Question Number 5
5

============================================================
 Question Id 640653588508 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue application with javascript file "app js" and markup file "index.html" .

--- PAGE 10 ---

indexhtml:
Body> {div id-"app Xldiv> kbody>
app js:
const Category { template: <div>{ {Sroute params name} } <router-View </router-Viewx< ]div>
const Error = {
template: <divx<slot> Page Not Found <lslot>Jdiv>
const Product =
template: <div> (div V-if-'filteredProducts-length > 0"> Idiv V-for= product in filteredProducts'> Name: {{product.name} } , Price: {{product price}} Udiv> <div> {Error V-else} No {{keyword}} Found {Error} <div> data() {
return {
keyword: this.Sroute-params name, products: [ { category: 'Mobile' . name: Samsung price: 1OK' } , { category: 'Mobile' name: Apple' price: '50K' }, { category: 'Laptop' name: Lenovo 1 , price: '70E' } ,
1,
},

--- PAGE 11 ---

computed: { filteredProducts () { return this products.filter( (product) product category-tolowerCase () this.keyword.tolowerCase()
}o
},
components: {
Error,
},
new VueRouter( { const router
routes: [
path: '/categoryl:name component: Category, children: [{path: product' component: Product }1, } { path: 1 *1 , component: Error } , 1,
}
hew Vue ( { el: '#app template: (div <router-view /></div>' router;
Suppose the application is running on "http Ilocalhost 8080" What will be rendered by the browser for the URL "http lllocalhost 8OBO#categonldesktoplproduct"?
Options
X Page Not Found 6406531963017.
laptop X Name: Lenovo; Price: 7OK 6406531963018.
6406531963019.

--- PAGE 12 ---

desktop No desktop Found
mobile Name: Samsung, Price: IOK X Name: Apple, Price: 50K 6406531963020.



============================================================
Question Number : 6
6

============================================================
 Question Id 640653588509 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question

--- PAGE 13 ---

Consider the following Vue application with javascript file "app js' and markup file "index.html" . index html Ebody <div id-"app xldiv> k/body>
app js const Product template: <div> <slot namez"title" No titled/slot> <slot No Description Given</slot> <slot name_"price" Flexible</slot> (div>
hew Vue ( { el: '#app template: <Product>
<p> <b>Lenovo Desktop</b> 8GB RAM, 512GB SSD Llpz <template V-slot:price> 61K
<template> <Product>
components: { Product,
},
Suppose the application is running on "http Ilocalhost 8Q8Q". What will be rendered by the browser for the URL "http Illocalhost: 8080/24"?
Options
No title Lenovo Desktop 8GB RAM, 512GB SSD 61K
6406531963021.
6406531963022. X

--- PAGE 14 ---

Lenovo Desktop 8GB RAM, S12GB SSD B1K
Lenovo Desktop 8GB RAM, 512GB SSD Flexible 6406531963023. X
No title Lenovo Desktop 8GB RAM; 512GB SSD Flexible 6406531963024. X



============================================================
Question Number 7
7

============================================================
 Question Id 640653588513 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 3
Question Label Multiple Choice Question Consider the below javascript program, and predict the output; if executed:
const data = { count: 10 };
const newData = {}
Object_defineProperty(newData, count get() return data-count; {
set(nelValue) data.count = newValue; }, H); console.log( "Before Update:" newData_ count) ; nelData.count 20 console.log( "After Update:" data.count) ;
Options

--- PAGE 15 ---

6406531963037. * Before Update: 10 After Update: 10
6406531963038. * Before Update: 10
Error
Before Update: 10 After Update: 20 6406531963039.
6406531963040. * Before Update: 10 After Update: undefined
Sub-Section Number 3
Sub-Section Id 64065384924
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 8
8

============================================================
 Question Id 640653588503 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2
Question Label Multiple Choice Question Which of the following is correct regarding the finally block of Promise?
Options
6406531962997. * It allows scheduling a function after the promise is rejected:
6406531962998. * It allows scheduling a function after the promise is resolved:
It allows scheduling a function when promise is either fulfilled or rejected. 6406531962999.
6406531963000. X None of these



============================================================
Question Number : 9
9

============================================================
 Question Id 640653588516 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0

--- PAGE 16 ---

Correct Marks : 2
Question Label Multiple Choice Question Which of the following statements is true? Options
6406531963049. * The data stored in session storage gets lost as soon as the page is refreshed:
6406531963050. * The data stored in local storage gets lost as soon as the system shuts down:
The data stored in session cookies gets lost as soon as the browser is closed. 6406531963051.
6406531963052. X AIl of these
Sub-Section Number
Sub-Section Id 64065384925
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 10
10

============================================================
 Question Id 640653588504 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the following Vue application with javascript file "appjs" and markup file "indexhtml" .

--- PAGE 17 ---

const Teams template: Kolli V-for'team in teams'> { {team.name}}<lixlol>
data () { return {
ceans: [
points: 827 }, name : Australia points: 820 }, India name:
1,
}
conat Rankinga { template: Kolli V-for'team in Bortedtean3 {{team-name} }< /lix</01> data () { return Teams data ()
}, computed: { sortedTeams ( ) { return this teams sort ( (teaml, team2) e { return teaml.points team2.points 11 Statement 1 H)
}
},
nen VueRouter ( { const router
route3: [
{path: component: Teams } , {path: Iranking component: Rankings } , 1 ,
nen Vue ( { el: #app template: Zdiv> Zrouterview 1 > Kidiv> router,
indexhtml:
div id= app T div 
Suppose the application is running on "http Illocalhost 8080"_ What will be rendered by the browser for the url "http Illocalhost 8080/#Jranking"
Options
6406531963001. * Australia
X India 6406531963002.
6406531963003.

--- PAGE 18 ---

1. Australia 2. India
1. India 2. Australia 6406531963004. X



============================================================
Question Number 11
11

============================================================
 Question Id 640653588507 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the following Vue application with javascript file "app js" and markup file "index.html" .

--- PAGE 19 ---

indexhtml:
rbody> <div id-"app >ldiv> klbody>
app:js:
const Category template: <div>{ {Sroute.params.name} }<router-viewz<lrouter-view><ldiv>
const Error L 1
template: <divz<slot> Page Not Found <lslotzldiv>
const Product template: <div> <div V-ifs'filteredProducts.length > 0' > <div V-for=' product in filteredProducts' > Name : {{product.name} } , Price: {{product.price} } <ldiv> <ldiv> <Error V-else> No {{keyword} } Found <lError> <ldiv>
data () return 1
keyword: this.Sroute.params name, products: [ {category: Mobile' name : Sansung price: '10K' }, {category: Mobile' name : Apple' price: '50K' }, { category: 'Laptop name : 'Lenovo' price: 70K' } , 1,
}

--- PAGE 20 ---

computed: 1 filteredProducts () { return this.products.filter ( (product) product.category.toLowerCase() F== this.keyword.toLowerCase()
},
},
components: { Error,
},
new VueRouter ( { const router
routes: [
path: '[category/ :nane component: Category, children: [{path: product component: Product }1, }, { path: T+! component: Error } ,
Iew Vue ( { el: '#app' template: 'divxcrouter-view Ixldivz' router,
Suppose the application is running on "http Iocalhost 8080". What will be rendered by the browser for the URL "http Illocalhost 8080# categorImobilelproduct"?
Options
6406531963013. * Page Not Found
laptop X Name: Lenovo_ Price: 70K 6406531963014.

--- PAGE 21 ---

desktop 6406531963015. X No desktop Found
mobile Name: Samsung, Price: 10K Name: Apple; Price: 50K
6406531963016.



============================================================
Question Number 12
12

============================================================
 Question Id 640653588510 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the below javascript program; and predict the output; if executed.
let * = 50
const objl = X : 10 func function (x) { console.log(x, 'and" this.x)
const 0bj2 = X : 20 func function () { console.log(x, and" this.x) obj1.func.call(this)
obj2.func.call(obj1)
Options
6406531963025. * 50 and 10
undefined and 20
6406531963026. 50 and 10

--- PAGE 22 ---

undefined and 10
6406531963027 . *50 and 20
50 and 20
6406531963028. *20 and 10
50 and 10



============================================================
Question Number 13
13

============================================================
 Question Id 640653588515 Question Type : MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question
Consider the below javascript program:
async function result (x) { const y = 6; return new Promise ((reject, resolve) = { if (((x 28) / (7 X) 2) = 1) rejectly ## 2) console.log( "Inside Promise") resolvely ## 3)
result(x).then( rej => console.log( "Promise rejected with the value rej), res => console.log("Promise resolved with the value res) ) .then(data => console.log( "Data received is data); return "6" })  finally(data = { console.log( "Data received is data); return "34" }) -then(data = console.log( "Data received is data))
Assuming the variable *x" passed to the "result" function i5 & whole number between 1 and 99 (including 1 and 99),what will be shown on the console, if the above program is executed?
Options
6406531963045. * Promise resolved with the value 36

--- PAGE 23 ---

Data received is 36 Data received is 6
Data received is 34
6406531963046. Inside Promise
Promise rejected with the value 36 Data received is undefined Data received is undefined
Data received is 34
6406531963047. * Promise rejected with the value 216 Data received is undefined
Data received is undefined
Data received is 34
Inside Promise 6406531963048.
Promise rejected with the value 216 Data received is undefined
Data received is undefined
Data received is 6
Sub-Section Number 5
64065384926 Sub-Section Id
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 14
14

============================================================
 Question Id 640653588511 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Max. Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) islare true regarding javascript? Options
6406531963029. * The "this" reference always refers to the global object inside an arrow function.

--- PAGE 24 ---

The "call" and "apply" functions are the same, if the calling function doesn't accept any arguments. 6406531963030.
A variable, declared using "var" outside any function, is accessible throughout 6406531963031 .
the program:
6406531963032. X AIl of these



============================================================
Question Number 15
15

============================================================
 Question Id 640653588514 Question Type MSQ Is Question Mandatory : No Calculator None Response Time NA Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Max Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) is/are true regarding JavaScript language?
function rule (num, obj) I1 some code here
rule(num, obj) ;
Options
In the above function call, the variable "num" is passed by value, assuming it to be holding a string literal: 6406531963041.
In the above function call; the variable "obj" is passed by reference, assuming it to be holding an object. 6406531963042.
6406531963043. X A variable declared using the keyword "var" will have the value "null" , until it is initialized.
6406531963044. X AIl of these
Sub-Section Number
Sub-Section Id 64065384927
Question Shuffling Allowed Yes
Is Section Default? null

--- PAGE 25 ---




============================================================
Question Number 16
16

============================================================
 Question Id 640653588512 Question Type MSQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2 Max. Selectable Options 0
Question Label Multiple Select Question Consider the below Vue class bindings: Code 1:
errorClass' ]"></div> <div :class-"[isActive ? activeClass
Code 2
<div class-"[ { activeclass isActive } , errorClass' ]"></div>
Which of the following statement(s) islare true?
Options
Both the code snippets will render the same HTML 6406531963033.
6406531963034. X Both the code snippets will render the different HTML
6406531963035. * The code snippet 2 will always render the element div with class "activeClass" and "errorClass" will only be applied, if the data variable "isActive" is truthy:
The code snippet 1 will always render the element div with class "errorClass" and "activeClass" will only be applied", if the data variable "isActive" is truthy. 6406531963036.



============================================================
Question Number 17
17

============================================================
 Question Id 640653588517 Question Type MSQ Is Question Mandatory No Calculator None Response Time : N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 2 Max Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) islare correct in the context of REST and GraphQL? Options
6406531963053. * Both REST and GraphQL are software architectural styles.

--- PAGE 26 ---

Both REST and GraphQL are in general used for fetching data from a remote 6406531963054.
storage.
6406531963055. * Every API must adhere to all the REST principles:
In GraphQL, a write operation should be performed explicitly via a mutation, in 6406531963056.
general:
Sem1 English1 64065339795
Section Id
Section Number : 2
Section type Mandatory or Optional : Online
Mandatory
Number of Questions 23
Number of Questions to be attempted 23
Section Marks 50
Display Number Panel : Yes
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 64065384928
Question Shuffling Allowed No
Is Section Default? null



============================================================
Question Number 18
18

============================================================
 Question Id 640653588518 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 0



################################################################################
# FILE: AppDev2 (2).pdf
################################################################################


============================================================
--- PAGE 1 ---

abstract clasa Filter<T ertends Number> { public abstract boolean isValid(T a) ; 6406532306834. X }
interface Filter<T ertends Number> { public boolean isValid(T a) ; }
6406532306835.
interface Filter<T extends Number> { public abstract poolean isValid(T a) ; public abstract boolean predicate(T a) ; 6406532306836. X }
AppDevz 64065348509
Section Id
Section Number : 11
Section type : Mandatory or Optional : Online
Mandatory
Number of Questions 17
Number of Questions to be attempted Section Marks 17
50
Display Number Panel Yes
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 640653100852
Question Shuffling Allowed No
Is Section Default? null

--- PAGE 2 ---




============================================================
Question Number 161
161

============================================================
 Question Id 640653689578 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 0
Question Label Multiple Choice Question
THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL - MODERN APPLICATION
DEVELOPMENT II (COMPUTER BASED EXAM)"
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT, PLS CHECK THE SECTION AT THE IQP FOR THE SUBJECTS REGISTERED BY YOU)
Options
6406532306837. YES
6406532306838. NO
Sub-Section Number 2
640653100853 Sub-Section Id
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 162
162

============================================================
 Question Id 640653689579 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following JavaScript code:

--- PAGE 3 ---

function promiseBuilder t) { return new Promise ( (res, rej) => { settimeout ( () const count Math-floor(t / 1000) if (count 7 3) [
res (count) } else rej(count
2)
1
t)
async function getbata() { let datal null, dataz = null
try { datal = await promiseBuilder (5000) } catch (e) { datal = 30
try { dataz await promiseBuilder (2000) } catch (e) { dataz 40
return datal + data2
Igetbata() then ( (res) => { console-log(8 # res)
} ,
(err) =}
console 1og(6 err)
What will be logged on to the console?
Options
6406532306839. *56
6406532306840. *272
6406532306841 .

--- PAGE 4 ---

360
6406532306842. *560



============================================================
Question Number 163
163

============================================================
 Question Id 640653689581 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question
Consider the Vue application with markup index.html and JavaScript app js

--- PAGE 5 ---

index html rbody> (div id-"app Xldiv> kybody>
app js const NavBar { template: <ul> (li> Home <li> <slot <li Bowling Average</lix slot> <ul>
Iconst Batsman = { template: <NavBar><li Batting Average</lix<lixStrikel Rate</li>< /NavBar>
components: { NavBar,
},
hew Vue ( { el: '#app template: <Batsman /> components: { Batsman,
},
Suppose the application is running on "http Iocalhost-8080" What will be rendered by the browser? Options
6406532306847 . 8 Home
Bowling Average
6406532306848. X Home
Bowling Average Batting Average
6406532306849. Home
Batting Average Strike Rate

--- PAGE 6 ---

Bowling Average Batting Average 6406532306850. X



============================================================
Question Number 164
164

============================================================
 Question Id 640653689583 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue app with markup index html and JavaScript appjs.

--- PAGE 7 ---

indexhtml body> Zdiv id-"app"><ldiv> klbody>
app js
const Dashboard 2 {
template: <div> This is dashboard for {{user name} } Kldiv> props: ['id'], data () { return {
users: [
{ id: 1, name : { id: 2, name : Userl' }, Userz' }, User3' },
{ id: 3, name :
1,
}
computed: { user () {
this.users.find( (user) 2> user.id E this.id) const user
if (user) {
return user
} else {
return this users [2]
}
const router new VueRouter ( { routes: [{ path: Idashboard/:id' true }1,
component : Dashboard, props
} new Vue ( { el: #app template: Krouter-view 1> router,
Suppose the application is running on "http Ilocalhost-8080" What will be rendered inside the router-view component of root component for the URL "http /127.0.0 L808O #Idashboard/8" 2 Options
6406532306855. * This is dashboard for User1
6406532306856. * This is dashboard for User2
6406532306857. This is dashboard for User3
6406532306858. X None of these

--- PAGE 8 ---




============================================================
Question Number 165
165

============================================================
 Question Id 640653689586 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue application with JavaScript app js and markup index.html
index html
body> <div id-"app"></div> klbody>
app js const players name : 'Rohit
role: Batsman runs: 397 },
Jaspreet' role: 'Bowler' wickets: 9 }, { name : 'Virat role: 'Batsman runs: 355 }o { name : 'Kuldeep role: 'Bowler' wickets: 10 }, name :
const Batsman
template: <div?<span V-fors"batsman in batsmans" > { {batsman name} } { {batsman.rung} } < / span>< /div> computed: batsmans ( ) [ return players.filter ( (player) => player.role Bowler 1 },
}
const Bowler template: <div<span V-for-"bowler in bowlers"> [ {bowler name} } : {{bowler.wickets} } </span < /div> computed: bowlers () return players filter ( (player) => player.role Batsman' ) }
}

--- PAGE 9 ---

const Players { template: {div> Ranking <router-view 1> <div>
new VueRouter ( [ const router
routes: [
path: ' /players component: Players, children: { path: component: Batsman, name : 'batsman } , {path: component: Bowler, name : 'bowler' } , 1,
},
]
hew Vue ( { el: '#app template: {router-view /> router,
Suppose the application is running on "htp Icalost 8Q8L" What will be rendered inside the router-view component of Players component by the browser for the URL 'http Illocalhost 8080#plaverslallrounder"?
Options
6406532306867_ X Jaspreet: Kuldeep:
6406532306868. X Jaspreet: 9 Kuldeep: 10
6406532306869. Rohit: Virat:
6406532306870. * Rohit:397 Virat:355



============================================================
Question Number 166
166

============================================================
 Question Id 640653689588 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0

--- PAGE 10 ---

Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue application with markup "index html" and javascript file "app js" .
indexhtml:
{style} heading { color: yellow;
rak-text color: blue;
<Istyle> (body> <div id_"app' <p :class-"[iteration ? 'heading' <Ip> {Idiv} <Ibody> {script src= Iscript-js"> <]script}
raw-text']"> {{displayText} }

--- PAGE 11 ---

appjs:
const app new Vue( { el: '#app  data: { iteration: 1, }, computed: displayText: function() { let result for (let 1 = 0; 1 < this.iteration; i++) result += sessionStorage.getItem( "data"); return result;
}, mounted() { const iteration
sessionStorage-getItem( "iteration") 2 parseInt(sessionStorage.getItem( "iteration")) + 2 : 1; if (iteration 9= 1 && iteration 4 7) { const data sessionStorage-getItem( "data"); console-log(data); if (!data) sessionStorage.data = "JS" ; else sessionStorage-data += data; sessionStorage.iteration = iteration + 2; window-location-reload() ;
Ifyou open the 'indexhtml' file in a browser, what content will be displayed on the browser screen after the automatic reloading of the browser tab stops? Options
6406532306878. * Black
6406532306879. X Blue
6406532306880. Yellow
6406532306881. * None of these



============================================================
Question Number 167
167

============================================================
 Question Id 640653689591 Question Type MCQ Is Question

--- PAGE 12 ---

Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the below javascript program, and predict the output assuming the variable "random_num" always has a value greater than &.
Note: Math random() method returs & random number from Q (inclusive) up to but not including (exclusive) const num "9";
new Promise((rej, res) => { const random_ num Math.floor(Math.random( ) # 10) ;
if (random num = num) rej(random_num) else res(num + num) ; H) . then(
(msg) => console-log( Some Data Came' ) (msg) => console-log("Some Data Lost") ) then(data => console-log("Data Sent"); return data; }) .then(num =} console. log(num));
Options
6406532306890. X Some Data Came
Some Data Lost
Some Data Lost
6406532306891 . * Some Data Came
Data Sent
Data Sent
6406532306892. Some Data Came
Data Sent
undefined
6406532306893. * Some Data Lost
Data Sent
undefined

--- PAGE 13 ---

6406532306894. * Some Data Lost
undefined
Data Sent



============================================================
Question Number 168
168

============================================================
 Question Id 640653689594 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the below javascript program, and predict the output if executed:
let X = 5; const objl = { X : 10 func function () { console.log(x # this.x)
const obj2 = { X : 20 func :3 0 = { console-log(this.x); obj1.func-call(obj2);
obj2.func();
Options
6406532306903. 20
100
6406532306904. * 5
NaN
6406532306905. X 20
NaN
6406532306906. *5
50

--- PAGE 14 ---

undefined 6406532306907.
100
6406532306908. * undefined
50
Sub-Section Number 3
Sub-Section Id 640653100854
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 169
169

============================================================
 Question Id 640653689580 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 2
Question Label Multiple Choice Question Consider the Vue app with markup index html and script appjs
index_html body> div id-"app"><ldiv> < /body>
app js ue . component ( 'NavBar { template: <divz This 1s navbar 4div>
lonst Model {
template: <div> This 1s model (div>
hew Vue ( { el: '#app' template: <div <NavBar 1 ><Modell><ldiv>
Suppose the application is running on "http Iocalhost-8080" What will be rendered by the browser?

--- PAGE 15 ---

Options
6406532306843. This is navbar
6406532306844. * This is model
6406532306845. * This is navbar
This is model
6406532306846. X None of these



============================================================
Question Number 170
170

============================================================
 Question Id 640653689592 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2
Question Label Multiple Choice Question Which of the following statements is false regarding promise in javascript? Options
6406532306895. * A promise has 3 states pending, fulfilled & rejected.
The promises can be chained to perform dependent tasks 6406532306896.
Promises can have only two states, Fulfilled and Rejected. 6406532306897.
6406532306898. X A promise constructor accepts an executor function, which in itself received 2 parameters for resolve and reject functions.
Sub-Section Number
Sub-Section Id 640653100855
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 171
171

============================================================
 Question Id 640653689582 Question Type : MCQ Is Question Mandatory - No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5

--- PAGE 16 ---

Question Label Multiple Choice Question Consider the following Vue app with markup index html and JavaScript appsjs.
indexhtml body Zdiv id= app kldiv> k/body>
app-js
const Dashboard L { template: Kdiv> This is dashboard for {{user name} } Kldiv> props: ['id'], data () { return {
users: [
Userl' }, Userz' }, User3' }, { id: 1, name: {id: 2, name : {id: 3, name:
1,
},
computed: { user () 1
this users find( (user) > user.id C this-id) const user if (user) {
return user
} else { return this-users[2]
},
const router new VueRouter ( { routes: [{ path: Idashboardl :id' true }1,
component : Dashboard, props
new Vue ( { el: #app template: Krouter-view 1 > router,
Suppose the application is running on "http Illocalhost 8080" What will be rendered inside the router-view component of root component for the URL "http Illocalhost 8O8O/dashboardll" ?
Options
6406532306851. This is dashboard for User1
6406532306852. * This is dashboard for User2

--- PAGE 17 ---

6406532306853. * This is dashboard for User3
6406532306854, * None of these



============================================================
Question Number 172
172

============================================================
 Question Id 640653689585 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the following Vue application with JavaScript appjs and markup indexhtml

--- PAGE 18 ---

index html
body <div id-"app"></div> k/body
appjs const players name: 'Rohit
role: Batsman runs: 397 },
Jaspreet' role: 'Bowler' wickets: 9 }, { name : 'Virat role: Batsman runs: 355 }, { name : 'Kuldeep ' , role: 'Bowler' wickets: 10 }, name :
const Batsman
template: <div><span V_ for="batsman in batsmans" > { {batsman.name} } {{batsman-runs} } < / span>< /div> computed: batsmans ( ) return players.filter ( (player) player.role Bowler' ) }
const Bowler template: <div?<span V-fors"bowler in bowlers"> [ {bowler name} } : I[ {bowler.wickets} }</span>< /div> computed: bowlers () { return players.filter ( (player) => player role Batsman 1
},

--- PAGE 19 ---

const Players { template: {div> Ranking <router-view 1 > <div>
new VueRouter ( [ const router
routes: [
path: Iplayers component: Players, children: { path: component: Batsman, name 'batsman } {path: component: Bowler, name : 'bowler' } , 1,
},
]
hew Vue ( { el: '#app template: {router-view /> router,
Suppose the application is running on "http Ilocalhost-808" What will be rendered inside the router-view component of Players component by the browser for the URL "http Jllocalhost 8080#players" 2
Options
Jaspreet: Kuldeep: 6406532306863.
6406532306864. * Jaspreet: 9 Kuldeep: 10
6406532306865. * Rohit: Virat:
6406532306866. * Rohit:397 Virat:355



============================================================
Question Number 173
173

============================================================
 Question Id 640653689587 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0

--- PAGE 20 ---

Correct Marks 4.5
Question Label Multiple Choice Question Consider the following Vue application with markup "index html" and javascript file "app js" .
index html:
{style> heading { color: yellow;
raw-text { color: blue;
{Istyle} <body> (div id-"app' {P :class-"[iteration 2 'heading" {Ip> (Idiv} </body> {script srcz" Iscript.js"> <]script>
raw-text ']"> {{displayText}}

--- PAGE 21 ---

appjs:
const app new Vue( { el: '#app" data: { iteration: 1, }, computed: displayText: function() { let result for (let 1 = 0; i <= this.iteration; i++) result += sessionStorage-getItem( "data") ; return result;
}, mounted() { const iteration
sessionStorage-getItem("iteration") 2 parseInt(sessionStorage-getItem("iteration")) + 2 : 1; if (iteration 2= 1 8& iteration < 7) { const data sessionStorage.getItem( "data") ; console.log(data); if (!data) sessionStorage.data "JS" ; else sessionStorage.data += data; sessionStorage.iteration iteration + 2; Window.location-reload();
});
Suppose you open the file "index.html" in a browser; what will be shown on the browser screen post which browser tab will not be reloaded programmatically?
Ifyou open the 'indexhtml' file in a browser; what content will be displayed on the browser screen after the automatic reloading of the browser tab stops? Options
6406532306871 , JSIS
6406532306872. * JSJSJS
JSJSJSJS 6406532306873.
6406532306874. X NaNNaNNaN

--- PAGE 22 ---

6406532306875. * NaNNaN
6406532306876. X NaNNaNNaNNaN
6406532306877. X None of these



============================================================
Question Number 174
174

============================================================
 Question Id 640653689589 Question Type : MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question Suppose you are organizing a ceremony to award the startup companies who have progressed considerably well in the past few years. You have received a lot of registrations_ The committee has decided to shortlist the companies based on the following 2 criteria: 1 The company must have a website 2 The company must have & capital of more than 400OO
Fill in the code1 code2, which can be used in Vuex Store to update the awardees" state variable with the objects of those companies who satisfy the above-mentioned criteria. The objects to be inserted in the awardees state variable must only have the company name and a random token generated in the "send_task" action function

--- PAGE 23 ---

const store nel Vuex.Storel { state companies [
name samplel website samplel_ coM capital 50000
name samplez' website null capital 75000
name sample3' website sample3_ com capital 42000
name sample4' website sample4.com capital 38000
1, awardees },
[]
mutations update_final(state, payload) {
for (company of state-companies) codez
}, actions send task function (context) { const token get token( ) ; 1l generates a random token code]
Options
codet: this Sstore_commit("update_final" , {"min" 40000, "token" token}); code2: if (company website [= null & & company capital > payload) { const obj = {; obj name = companyname; obj token = paylad.token state_awardees-push(company) 6406532306882. 8

--- PAGE 24 ---

codel: context commit("update_final" , 40OOO, token); code2: if (companywebsite I= null && capital payload) 6406532306883. X awardees-push(company)
codel: this_Sstore commit(' "update_final" , 4OOOO, token); code2: if (company website [= null && capital payload min) 6406532306884. X awardees-push(company)
codel: context commit(' "update_final" , {"min" 400O0, "token" token}); code2: if (company website [= null && company capital payload.min) { const obj = {; obj name = company name; obj token = paylad token stateawardees-push(company)
6406532306885.
Sub-Section Number 5
640653100856 Sub-Section Id
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 175
175

============================================================
 Question Id 640653689584 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2 Max Selectable Options 0
Question Label Multiple Select Question Which of the following is/are true regarding JSON Web Tokens? Options
Each token has three components, header, payload and signature 6406532306859.
6406532306860. * Each token has two components, payload and signature:
Each component of the token is encoded using Base-64. 6406532306861.
Components of the token are joined using period: 6406532306862.

--- PAGE 25 ---




============================================================
Question Number 176
176

============================================================
 Question Id 640653689590 Question Type MSQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2 Max. Selectable Options 0
Question Label Multiple Select Question
Which of the following statement(s) is/are true, regarding REST and GraphQL? Options
GraphQL helps to fetch exactly the same data which is needed, and avoids over fetching as well as under fetching 6406532306886.
In general, a GraphQL response always returns 200 status code, with the "error" field containing the errors (if any): 6406532306887_
A REST API provides multiple endpoints to access multiple resources. 6406532306888.
6406532306889. X None of these.
Sub-Section Number
Sub-Section Id 640653100857
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 177
177

============================================================
 Question Id 640653689593 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Max. Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) islare correct using Vuex? Options
Vuex is a state management library for Vuejs applications: 6406532306899.
6406532306900. X Using Vuex always becomes difficult when an application scales.
Vuex provides actions for performing asynchronous operations 6406532306901 .

--- PAGE 26 ---

6406532306902. * The Vuex getters are not reactive:
MLT
Section Id 64065348510
Section Number : 12
Section type : Mandatory or Optional : Online
Mandatory
Number of Questions 12
Number of Questions to be attempted 12
Section Marks 50
Display Number Panel Group AII Questions Yes
No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 640653100858
Question Shuffling Allowed No
Is Section Default? null



============================================================
Question Number 178
178

============================================================
 Question Id 640653689595 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 0
Question Label Multiple Choice Question
THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL - MACHINE LEARNING TECHNIQUES (COMPUTER BASED EXAM)"
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT?



################################################################################
# FILE: AppDev2 (3).pdf
################################################################################


============================================================
--- PAGE 1 ---

students stream() filter(3 ~> 8 . gpa 7= 3.0) map(8 ~> 8.gpa <= 3.8) forEach(8 ~> Systen out println(8.name)) ;
AppDevz 64065353267
Section Id
Section Number : 11
Section type : Mandatory or Optional : Online
Mandatory
Number of Questions 17
Number of Questions to be attempted 17
Section Marks 50
Display Number Panel Yes
Section Negative Marks
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 640653112624
Question Shuffling Allowed No
Is Section Default? null



============================================================
Question Number 172
172

============================================================
 Question Id 640653770591 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 0

--- PAGE 2 ---

Question Label Multiple Choice Question
THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL : MODERN APPLICATION
DEVELOPMENT II (COMPUTER BASED EXAM)"
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT, PLS CHECK THE SECTION AT THE TOP FOR THE SUBJECTS REGISTERED BY YOU)
Options
6406532577644. YES
6406532577645. *NO
Sub-Section Number 2
Sub-Section Id 640653112625
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 173
173

============================================================
 Question Id 640653770592 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question
Consider the below javascript program:

--- PAGE 3 ---

var first = 30 const obj1 = { first: 50 second: 0 v { console-log( "Value:
this.first);
const obj2 = { first: 80 second: function () { console-log( "Value: this-second();
this.first);
obj2-second_call(obj1);
What will be the output of the program, if executed in a REPL environment? Options
Value: 80 6406532577646. X Value; 50
Value; 80 X Value: 30 6406532577647.
Value; 50 X Value; 50 6406532577648.
Value: 50 Value: 30
6406532577649.
Value: 30 Value; 30 6406532577650. X



============================================================
Question Number 174
174

============================================================
 Question Id 640653770593 Question Type MCQ Is Question

--- PAGE 4 ---

Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question
Consider the below JavaScript code:
function isValidAge(age) { return !(age 7 18)
const validAgeParams { voter_id: 123 constituency: New Delhi'
const teenageParams = age_criteria: <18'
let some value;
console. log( isValidAge( some_value) 2 { name ABC ' (lisValidAge(19) && validAgeParams)
name XYZ ' (isValidAge( 19) && teenageParams)
);
What will be the output of the above program, assuming the value of the variable "some_value" is less than 18?
Options
ABC name :
6406532577651. *
6406532577652.

--- PAGE 5 ---

name : ABC ' voter id: 123, constituency: New Delhi
XYZ name:
6406532577653. X
name: ABC age_criteria: <18
6406532577654. X



============================================================
Question Number 175
175

============================================================
 Question Id 640653770594 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 3
Question Label Multiple Choice Question
Consider the below JavaScript program:

--- PAGE 6 ---

const promisel = new Promise( (resolve, reject) => { setTimeout(() = { resolve( 'First promise resolved' ); }, 1000) ; H);
promisel then( (result) = { console.log(result); return new Promise( (resolve, reject) => { setTimeout( ( ) 3 { resolve( 'Second promise resolved' ); } , 3000) ; H); H) then( (result) = { console-log(result); return new Promise( (resolve, reject) =} { setTimeout(() 3 { reject( ' Third promise resolved' ); }, 3000) ; H); H) then( (result) = { console-log(result); H) catch( (error) = { console-log("Promise chain interrupted Reason: H);
error) ;
What will be the output of the above program, if executed? Options
First promise resolved Second promise resolved 6406532577655. * Third promise Resolved
The program will crash without showing any output 6406532577656. X
First promise resolved Second promise resolved Promise chain interrupted. Reason: Third promise resolved 6406532577657.

--- PAGE 7 ---

First promise resolved Second promise resolved Promise chain interrupted: Reason: Third promise resolved 6406532577658. X Third promise Resolved
First promise resolved 6406532577659. X Second promise resolved



============================================================
Question Number 176
176

============================================================
 Question Id 640653770601 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 3
Question Label Multiple Choice Question
Consider the following Script embedded in an HTML document:
let Obj1 {model: 'AIR101 brand: AIRBUS type: 'Passenger' } let Obj2 = {proto ; Objl, wheels: 36 engines: 4}
console-log(Obj2.model) console-log(Object_ keys (Obj2) - length) console-log(Obj1_engines)
What will be the output on console, if the HTML document is rendered using a browser? Options
AIR1O1 2 undefined
6406532577688.
undefined 2 4
6406532577689. X

--- PAGE 8 ---

AIR1O1 5 undefined
6406532577690. X
AIR1O1 undefined undefined
6406532577691. *



============================================================
Question Number 177
177

============================================================
 Question Id 640653770604 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 3
Question Label Multiple Choice Question Fill in property_name definition; which can be used in Vuex Store to update the "best_food" state variable with the objects of those food items which have their calorific value less than 300_
const store new Vuex. Storel { state:{ foods: [ {"name "Sandwich calories":100} , {"name "Pizza calories 1250} , {"name 'chips calories 700} 1, best_food: []
property_nalie get best_food: function(state) {
definition =========
==========
H,
Options

--- PAGE 9 ---

property_name actions, definition:
state.foods.forEach( food => { if (food.calories 4 300) { context.best food push(food)
H);
6406532577700. X
property_name actions, definition:
state.foods.forEach(food =} if (food calories 4 300) { state.best_food.push(food)
H);
6406532577701. *
property_name mutations, definition:
state.foods.forEach(food =} if (food.calories { 300) { context best_food.push(element)
H);
6406532577702. X
property_name mutations, definition: state.foods.forEach (food => if (food.calories 0 300) { state.best_food.push(element)
H);
6406532577703.
Sub-Section Number 3
Sub-Section Id 640653112626
Question Shuffling Allowed Yes

--- PAGE 10 ---

Is Section Default? null



============================================================
Question Number 178
178

============================================================
 Question Id 640653770602 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 2
Question Label Multiple Choice Question Consider the following JavaScript code snippet:
11 code Snippet 1 sessionStorage. setItem( username course user ); let storedusername sessionStorage getItem( 'username' ) ;
11 code Snippet 2 sessionStorage.removeltem( username ); let removedusername sessionstorage.getItem( - username );
11 Code Snippet 3 sessionstorage.clear(); let clearedstorage sessionstorage.username;
What will be the values of 'storedUsername', 'removedUsername', and 'clearedStorage' after the execution of the above code snippets? Options
6406532577692. * storedUsername: 'course_user' , removedUsername: null;, clearedStorage: null
storedUsername: 'course_user' , removedUsername: null, clearedStorage: 6406532577693. undefined
storedUsername: 'course_user', removedUsername: undeiined; clearedStorage: 6406532577694. X null
storedUsername; 'course user' , removedUsername: undefined, clearedStorage: 6406532577695. * undefined

--- PAGE 11 ---

Sub-Section Number
Sub-Section Id 640653112627
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 179
179

============================================================
 Question Id 640653770595 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question
Consider the below JavaScript program:
const promisel = neh Promise((resolve, reject) 3 { setTimeout(() = { resolve( 'First promise resolved' ); }, 1000) ; H);
promisel then( (result) =} { console-log(result); return new Promise( (resolve, reject) =} { setTimeout(() 3} resolve( ' Second promise resolved' ); }, 3000); H); H) then( (result) =} console-log(result); return new Promise( (resolve, reject) => { setTimeout(() 3 { resolve( 'Third promise resolved' ); }, 3000); H);
then( (result) => { console-log(result);
catch( (error) =} { console.log( "Promise chain interrupted Reason: H);
error); 

--- PAGE 12 ---

Considering the asynchronous nature of promises in the above JavaScript program, what is the minimum time (in seconds) it will take for the entire execution to complete?
Options
6406532577660. * The program will never end
6406532577661. * 0 second
6406532577662. X 1 second
6406532577663. 7 seconds
6406532577664. X 9 seconds



============================================================
Question Number 180
180

============================================================
 Question Id 640653770607 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the following Vue application with markup "index.html" and JavaScript file "app:js" .

--- PAGE 13 ---

index html:
(div id 'app <input V-model course @input <p> {{role}} </p> (/div>
'do_something'
appjs:
new Vue( { el '#app" data : { course "#app role user },
mounted () { try { this.course localStorage-getIten( "course") -split(" ")[o]; this.role localStorage-getItem( course") -split(" ")[1]; localStorage-setIten("course localStorage.getItem( "course")  split(" ")[O] + + this.course); } catch { this.course "MAD_II" this.role "admin" ;
} ,
methods : { do_something() { localstorage.setItem( "course this.course) ; localStorage.setItem( "role" this_role);
Suppose you open "indexhtml" file in a browser, and type the text "App Dev" in the text box shown (after removing the previous text; if any), and hard refresh the page twice, without clicking anywhere: What will be the value shown in the text box, and the "age" placeholder, respectively? Options
6406532577712. X MAD_II, admin
6406532577713. X App, Dev

--- PAGE 14 ---

6406532577714. App, App
6406532577715. *Dev, App
Sub-Section Number 5
Sub-Section Id 640653112628
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 181
181

============================================================
 Question Id 640653770596 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2 Max Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) islare correct regarding web storage APIs? Options
Web Storage APIs provide a way to store key-value pairs persistently on the 6406532577665.
client side.
Web Storage APIs include "localStorage" and "sessionStorage". 6406532577666.
6406532577667. * Data stored in "localStorage" is automatically cleared when the browser
session ends.
6406532577668. * The "sessionStorage" allows data to persist across browser sessions:



============================================================
Question Number 182
182

============================================================
 Question Id 640653770598 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 2 Max. Selectable Options 0
Question Label Multiple Select Question Which of the following is a valid function signature for an action function in Vuex?
Options

--- PAGE 15 ---

async actionFunction context ) { }
6406532577673.
async actionFunction ( { state, commit } payload ) { }
6406532577674.
6406532577675. X async actionFunction context, payload1, payload2 ) { }
async actionFunction ( { context, commit } ) { } 6406532577676. X



============================================================
Question Number 183
183

============================================================
 Question Id 640653770600 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 2 Max. Selectable Options 0
Question Label : Multiple Select Question
Select the statements that incorrectly describe characteristics or practices related to RESTful APIs. Options
6406532577683. *Stateless communication
Use of SOAP for data exchange 6406532577684.
6406532577685. * Emphasis on nouns (resources) in URIs
Strict requirement for XML as the data format 6406532577686.
6406532577687 * Utilization of standard HTTP methods
Sub-Section Number
640653112629 Sub-Section Id
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 184
184

============================================================
 Question Id 640653770599 Question Type MSQ Is Question

--- PAGE 16 ---

Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Max Selectable Options 0
Question Label Multiple Select Question Which of the following statement(s) is/are true regarding Single Page Applications (SPA) and Progressive Web Apps (PWA)?
Options
6406532577677. X SPAs load entire web pages from the server for each user interaction:
PWAs can be installed on a user's device and accessed from the home screen: 6406532577678.
SPAs often rely on client-side routing to update the content dynamically: 6406532577679.
6406532577680. * PWAs always require an internet connection to function:
SPAs may result in faster user experiences as they avoid full-page reloads. 6406532577681.
PWAs use service workers to enable offline capabilities. 6406532577682.



============================================================
Question Number 185
185

============================================================
 Question Id 640653770603 Question Type MSQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 3 Max Selectable Options 0
Question Label Multiple Select Question Identify the correct statement(s) about the behavior of promise chains in JavaScript Options
6406532577696. X A "finally" block always comes at the end of the promise chain:
6406532577697. X Every "catch" block must always be preceded by a "then" block
A promise chain may consist of a number of "then" blocks. 6406532577698.
The "finally" block always gets executed, irrespective of the promise outcome: 6406532577699.



============================================================
Question Number 186
186

============================================================
 Question Id 640653770605 Question Type MSQ Is Question

--- PAGE 17 ---

Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Max Selectable Options 0
Question Label Multiple Select Question Consider the below Vue class binding: Scriptjs: var app new Vue( { el: '#app data classObj 1s active: true completed: false }, myClass: is_active status: true
Code 1:
(div :class="classobj"></div>
Code 2
(div :class-"[status ? myclass 1">/div>
Which of the following statements is/are true, assuming both code 1 and code 2 are part of app object?
Options
The code snippet 1 will render the div element with class "completed" , if the "completed" property of "classObj" is set to true: 6406532577704.
6406532577705. * The code snippet 2 will render the div element with class "completed" , if the data variable "status" is set to true:
Both the code snippets will render same HTML 6406532577706.

--- PAGE 18 ---

6406532577707. *Both the code snippets will render different HTML
Sub-Section Number
Sub-Section Id 640653112630
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 187
187

============================================================
 Question Id 640653770597 Question Type MSQ Is Question Mandatory - No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5 Max. Selectable Options 0
Question Label Multiple Select Question
Consider the below Vue component template and script definitions that use Vue router.

--- PAGE 19 ---

Template: <template> (div} <hl {{ pageTitle }}/hl> crouter-link to " /home v-if_"showHomeLink >Hone< [router-link> <router-link to=" /about V-if_"showAboutLink" About</router-link; crouter-view a/router-view> (Idiv> <[template> Script: <script> export default { name: 'App" datal) { return pageTitle: Vue Router Demo showHomeLink: true, showAboutLink: false, }; }, watch: 'froute-path' () { if (this.froute.path ZZ= [home' ) { this.showAboutLink true; this-showHomeLink false; this-pageTitle 'Home Page } else it (this.froute-path ESS= [about' ) { this-shonAboutLink false; this.showHomeLink true; this-pagetitle About Page ; } else { this-pageTitle 'Vue Router Demo ;
}, }, }; <]script>
Assuming that the corresponding routes are properly configured, what does this component structure accomplish? Options
It displays a web page with a heading title "Vue Router Demo" and two 6406532577669. X navigation links to "Home" and "About:'

--- PAGE 20 ---

It dynamically updates the heading title based on the route and conditionally 6406532577670. shows navigation Iinks to "Home" and "About:'
6406532577671. * It has a bug and will throw a runtime error
The heading title is populated with the value "Vue Router Demo" when the user 6406532577672. opens the app for the first time.



============================================================
Question Number 188
188

============================================================
 Question Id 640653770606 Question Type MSQ Is Question Mandatory No Calculator None Response Time : N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 4.5 Max. Selectable Options 0
Question Label Multiple Select Question Consider the below application with markup "index.html" and JavaScript file "app js" .

--- PAGE 21 ---

Filename: index html abody> <div id-"app">k]div? (script src = 'https: [Icdn. jsdelivr net/npm/vue@2/dist]vue.js"></script> (script src= "https:E [Junpkg-com/vue-router@3.0.0/dist/vue-router.js">k/script> <script src-"app.js"></script> </body>
Filename: appjjs const records = { 1: {albums: "Heartrisers songs: 20_ genre: 4}, 2: {albums: "Pianobind" songs: 13, genre: 5}
const notFound { template: chlxUnknown record! </hl> } const myRecords = { template: <hlx{{record albums}} has {{record.songs}} songs across {{record. genre}} genres. </hl> data() return {record: records[this.troute.params.id]} },
const router neh VueRouter( { routes: [ {path: Irecords/:id" component : myRecords } , {path: 1#T component: notFound }, 1, H)
nel Vue( { el: '#app" template: (divxcrouter-view [>< [div? router , H)
Suppose the application is running on "http://127.0.0.1:8080" , select the correct option(s)? Options
For the endpoint; http.I/127.0.0.1:8080/records/1, The browser will render: 6406532577708. X Heartrisers has 20 songs across 4 genres

--- PAGE 22 ---

For the endpoint, http:I/127.0.0.1.8080/#Irecords/2, The browser will render: 6406532577709. Pianobind has 13 songs across 5 genres:
For the endpoint, http:I/127.0.0.1.8080/#/records, The browser will render: 6406532577710. Unknown record?
For the endpoint, http:I/127.0.0.1.8080/#Irecords/3, The browser will render: 6406532577711, * Unknown record?
MLT
Section Id 64065353268
Section Number : 12
Section type : Online
Mandatory or Optional : Mandatory
Number of Questions 12
Number of Questions to be attempted 12
Section Marks 50
Display Number Panel : Yes
Section Negative Marks
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 640653112631
Question Shuffling Allowed Is Section Default? No
null



################################################################################
# FILE: AppDev2 (4).pdf
################################################################################


============================================================
--- PAGE 1 ---

Options
public static Void printMostImpressiveAct (<7> performers) 6406532867113. X
public static < eztends Performer> void printMostImpressiveact (T[] perf ormer:)
6406532867114.
public static < extends Magician> void printMostImpressiveAct (T [] perf ormers) 6406532867115. X
public static void printMostImpressiveAct (Performer[] performers) 6406532867116.
AppDevz 64065360929
Section Id Section Number : Section type : Mandatory or Optional : Number of Questions Number of Questions to be attempted Section Marks Display Number Panel Section Negative Marks Group AIl Questions Enable Mark as Answered Mark for Review and Clear Response Section Maximum Duration : Section Minimum Duration : Section Time In : Maximum Instruction Time : Sub-Section Number Sub-Section Id Question Shuffling Allowed
Online Mandatory 17 17 50 Yes
No
No
Minutes
640653126859 No



============================================================
Question Number 105
105

============================================================
 Question Id 640653852439 Question Type MCQ Correct Marks 0 Question Label Multiple Choice Question THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL : MODERN APPLICATION DEVELOPMENT II (COMPUTER BASED EXAM)"

--- PAGE 2 ---

ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT, PLS CHECK THE SECTION AT THE IQP FOR THE SUBJECTS REGISTERED BY YOU) Options 6406532867157. YES 6406532867158. *NO
Sub-Section Number Sub-Section Id Question Shuffling Allowed 2
640653126860 Yes



============================================================
Question Number 106
106

============================================================
 Question Id 640653852440 Question Type MCQ Correct Marks 2 Question Label Multiple Choice Question Consider the below JavaScript program
const first = "Hello 3"
const obj1 first: "Hello 1" secondFunc: function () { console.log(this.first);
const obj2 first: "Hello 2" secondFunc: function () { console.log(this.first); this-secondFunc() ;
obj1_secondFunc.apply(obj2, [2 , 5, 9]);
What will be the output of the above program, if executed?
Options 6406532867159. * Hello 1 6406532867160. * Hello 1 Hello 2 6406532867161 . Hello 2

--- PAGE 3 ---

6406532867162. 8 The program will result in an infinite loop



============================================================
Question Number 107
107

============================================================
 Question Id 640653852442 Question Type MCQ Correct Marks 2 Question Label Multiple Choice Question Consider the following Vue application with markup "index.html" and JavaScript file "app js'
index html:
div id 'app <my-comp> <template #header> This is header content <Itemplate>
<template #footer> This is footer content <[template>
<p> This is some content < /p> my-comp> <Idiv; <script Src 'app.js > (Iscript>
appjs:
Vue_ component ( "myComp' { template (div> <p> <slotxa/slot> <lp> <p> aslot name-"footer">/slot> <p> <[div>
H)
const app nel Vue( { el '#app' H)
Suppose you open the "index.html" file in a browser: What will be rendered by the browser?
Options 6406532867167. * This is header content This is footer content

--- PAGE 4 ---

This is some content 6406532867168. This is footer content This is some content 6406532867169. 8 This is some content 6406532867170. This is some content This is header content 6406532867171 . This is some content This is footer content
Sub-Section Number Sub-Section Id Question Shuffling Allowed 3
640653126861 Yes



============================================================
Question Number 108
108

============================================================
 Question Id 640653852441 Question Type MCQ Correct Marks 3 Question Label Multiple Choice Question

--- PAGE 5 ---

Consider the following application with markup index html and script app js
index html:
<body> <div id-"app" > <router-view></router-view> <Idiv> 4 [body>
appjs:
const Header 3 template: <div This is header <router-view /> </div>
const Error template: <div> 404 Page not found< /div>
const Profile { template: <div> Welcome to profile page</div>
const routes 3 [
path: 1' component : Header , children: [ path: profile component: Profile }, {path: component: Error }, 1, }, 4 const router new VueRouter( { routes, H) nel Vue( { el: #app router , H)
Suppose the application is running on http:I12Z.LL 1.8QBC What will be rendered in the browser?
Options 6406532867163. This is header 404 Page not found 6406532867164. 8 404 Page not found This is header 6406532867165. * Welcome to profile page This is header 6406532867166. * This is header Welcome to profile page

--- PAGE 6 ---




============================================================
Question Number 109
109

============================================================
 Question Id 640653852444 Question Type : MCQ Correct Marks 3 Question Label Multiple Choice Question Consider the below JavaScript program:
nel Promise( (error, pass) => { if (5 ZZ "5") error(5) else pass(8) H) then(d => console-log("Checkpoint 4" d); throw new Error(20); return d # 5; H) then(d 3> { console-log( "Checkpoint 2" d); return d; }, d 3> { console-log( "Checkpoint 5" d.message); return d.message # 2; }) catch(e => console-log( "Checkpoint 3" e. message) ; return e.message # 2; }).finally(d 3> console-log( "Checkpoint 1" d); return d # 5; H).then(d => console-log( "Checkpoint 6" , d); return d # 5; H)
What will be the output of the above program?
Options 6406532867176. 8 Checkpoint 4 5 Checkpoint 5 20 Checkpoint 1 undefined Checkpoint 6 40 6406532867177. Checkpoint 4 5 Checkpoint 3 20 Checkpoint 1 undefined Checkpoint 6 NaN 6406532867178. Checkpoint 5 undefined Checkpoint 1 undefined Checkpoint 6 NaN

--- PAGE 7 ---

6406532867179. 8 Checkpoint 5 undefined Checkpoint 1 16 Checkpoint 6 80 6406532867180. X Checkpoint 5 undefined Checkpoint 1 undefined Checkpoint 6 16



============================================================
Question Number 110
110

============================================================
 Question Id 640653852445 Question Type MCQ Correct Marks 3 Question Label Multiple Choice Question

--- PAGE 8 ---

Consider the following Vue application with markup "indexhtml" and JavaScript file app js' index html:
<div id app <input V-model 'phrase" @input <p> {{marks}} </p> <Idiv> <script scr 'app.js"></script>
compute marks
app js:
new Vue( { el '#app' data { phrase 'AppDev' marks 50, },
mounted() { this-phrase "Bravo 3 this_marks 50;
if (localStorage.marks) { this-phrase 4= "2"; this.marks parseInt(localStorage.marks) + 20; } else { this.phrase += "1"; this.marks #= 10;
},
methods { compute_marks() { localStorage.setItem( "phrase" this.phrase); localStorage.setItem( "marks this.marks 10) ;
Suppose you open "index html" file in a browser; and type the text "Hurray" in the text box shown (after removing the previous text, if any), and hard refresh the page 7 times, without clicking anywhere. What will be the value shown in the text box, and the "marks" placeholder; respectively?
Tip: The "oninput" event occurs immediately after the value of an element has changed.
Options 6406532867181, * Bravo1, 70 6406532867182. Bravo2, 90 6406532867183. * Bravo1, 60 6406532867184. * Bravo2, 70 6406532867185. * Bravo1, 80



============================================================
Question Number 111
111

============================================================
 Question Id 640653852447 Question Type MCQ

--- PAGE 9 ---

Correct Marks 3 Question Label Multiple Choice Question Consider the below JavaScript program; and predict the output; if executed.
async function exam ( let X = await new Promise((res, rej) =} res(2 Il 0)); console.log("Statement 1"); let y = await new Promise((res, rej) =} res(0 && 2)); console.log( "Statement 2" 'gives result 05 1 X + Y);
exam() ; console-log("Statement 3");
Options 6406532867190. 8 Statement 3 Statement 1 Statement 2 gives result as 4 6406532867191 . Statement 3 Statement 1 Statement 2 gives result as 2 6406532867192. Statement 3 Statement 1 Statement 2 gives result as 0 6406532867193. * Statement 1 Statement 3 Statement 2 gives result as 4 6406532867194. *Statement 1 Statement 3 Statement 2 gives result as 2



============================================================
Question Number 112
112

============================================================
 Question Id 640653852448 Question Type MCQ Correct Marks 3 Question Label Multiple Choice Question

--- PAGE 10 ---

Consider the following Vue application with markup index html and JavaScript file app js
File: index html
<div id-"app"></div> (script Src= 'script.js"></script>
File: scriptjs
nel Vue( { el: '#app ' template: <div> Status: {{message}}<br> ETA: {{ETA}} ([div; data: { message: ETA: 10, }, beforeCreatel) { this.message + "Creating, this.ETA -= 1 }, created() { this.message += "Created, this.ETA -= 1 }, beforelount() { this message += "Mounting, this.ETA -= 1 }, mounted() { this.message += "Mounted" this.ETA -= 1 },
Suppose the application Is running on http:/ /127.0.0 1:8080. What will be rendered by the browser?
Options 6406532867195. *Status: Creating, Created, Mounting, Mounted ETA: 6 6406532867196. Status: Created, Mounting; Mounted ETA: 7 6406532867197. *Status: Mounting; Mounted ETA: 8 6406532867198. *Status: Mounted ETA: 9

--- PAGE 11 ---




============================================================
Question Number 113
113

============================================================
 Question Id 640653852451 Question Type : MCQ Correct Marks 3 Question Label Multiple Choice Question Consider the following JavaScript code.
const library = { name : "Central Library" books: [ {title: "Book A" author: Author A" }, {title: "Book B" author: "Author B" }, { title: "Book C" author: "Author C" }, 1, location: "IIT Madras };
let propertyList let bookDetails =
for (let key in library) { if (key "books") for (let book of library[key ]) { bookDetails 4= #{book.title} by #{book-author},
} else { propertyList += key +
console-log(propertyList); console-log(bookDetails);
What will be the output of the above code snippet on the console of the browser? Options
name books location Book A by Author A, Book B by Author B, Book € by Author €, 6406532867207. X
Central Library IIT Madras Book A by Author A, Book B by Author B, Book C by Author C, 6406532867208. X
name location Book A by Author A, Book B by Author B, Book C by Author C,
6406532867209.

--- PAGE 12 ---

Central IIT Book A by Author A, Book B by Author B, Book € by Author C, 6406532867210. X



============================================================
Question Number 114
114

============================================================
 Question Id 640653852452 Question Type MCQ Correct Marks 3 Question Label Multiple Choice Question Consider the following HTML snippet that uses Vue 2 using CDN in the script js iile
Filename: index html
(div id_"app" <pXCounter: {{ counter }}/p} <p}Computed Value: {{ computedValue }}/p> <[div>
Filename. scriptjs nek Vue( { el: "#app" data: { counter: 0, }, computed: computedValuel) { return this.counter * 2; }, }, watch: counter(newVal, oldVal) console.log( Counter changed from f{oldVal} to f{newVal} ); }, }, mounted() { setInterval(() = { this-countert+; }, 1000); }, H);
What will be displayed in the console?
Options 6406532867211, *Counter changed from 0 to 2, Counter changed from 2 to 4, Counter changed from 4t0 6, 6406532867212. Counter changed from 0 to 1, Counter changed from 1 to 2, Counter changed

--- PAGE 13 ---

from 2t0 3, 6406532867213. * Counter changed from 1 to 3, Counter changed from 3 to 6, Counter changed from 6 to 12, 6406532867214. 8 error message



============================================================
Question Number 115
115

============================================================
 Question Id 640653852454 Question Type MCQ Correct Marks : 3 Question Label Multiple Choice Question Suppose you are organizing a felicitation program for the students with exemplary performance in the BS program: You have the scorecard of all the students. The administration has decided to shortlist the students based on the following 2 criteria: 13 The student must have an "S" in their MAD Il project 2. The overall CGPA of the student must be greater than 8
Fill in the code1 & code2, which can be used in Vuex Store to update the awardees' state variable with the objects of those students who satisfy the above-mentioned criteria_ The objects to be inserted in the "awardees state variable must only have the student ID and a random token generated in the "send task" action function. const store new Vuex- Store( { state bs_program [
student_id stul001' mad2_grade '5' cgpa 8 . 35
}, { student_id stu100z' mad2_grade 'A' cgpa 8.78 }, { student_id stu1003' mad2_grade '5' cgpa 9.1 }, { student_id stu1004' mad2_grade '5' cgpa 7.44 },
1, awardees
[J
},
mutations { update_final(state, payload) {
for (student of state-bs_program) codez
}, actions send task function (context) { const token get token(); 11 generates a random token code1

--- PAGE 14 ---

Options
code1: this Sstore commit("update_final" , {"min" 8, "token" token}); codez: if (studentmad2_grade I= "S" && student_cgpa > 8) { const obj = {; obj student_id = studentstudent_id; objtoken = payload.token state awardees push(student) 6406532867219. X
code1: context_commit("update_final" , 8,token); code2: if (mad2_grade I= "S" && cgpa > 8X awardees-push(company)
6406532867220. X
code1: this Sstore commit("update_final" , 8, token); code2: if (mad2_grade I= "S" && cgpa > 8X awardees push(company)
6406532867221 . 8
codel: context commit("update_ final" , {"min" 8, "token" token}); code2: if (studentmad2_grade != "S" && studentcgpa > 8) { const obj = {; obj student_id = student student_id; obj token = payload.token state awardees-push(student)
6406532867222.
Sub-Section Number Sub-Section Id Question Shuffling Allowed
640653126862 Yes



============================================================
Question Number 116
116

============================================================
 Question Id 640653852443 Question Type MSQ Correct Marks 2 Max Selectable Options 0 Question Label Multiple Select Question Consider the below Vue class binding and select the most appropriate option(s).
classB]"></div> <div V-bind:class-"[isclassa 2 classA
Options 6406532867172. * The classes, namely "classA" and "classB" will always be applied to the div element; 6406532867173. The class, namely "classB" will always be applied to the div element: 6406532867174. The class, namely "classA" will only be applied to the div element; if the

--- PAGE 15 ---

variable "isClassA" evaluates to true. 6406532867175. The class, namely "classB" will only be applied to the div element; if no variable with name "isClassA" exists.



============================================================
Question Number 117
117

============================================================
 Question Id 640653852446 Question Type MSQ Correct Marks 2 Max. Selectable Options 0 Question Label Multiple Select Question Which of the following statement(s) is/are incorrect regarding Vuex? Options 6406532867186. 8 A Vuex store provides a single source of truth that can drive the application: 6406532867187. It provides a variable named "this Svuexstore" to allow components to access the store data: 6406532867188. component cannot have its own local state, if the application uses Vuex. 6406532867189. The mutations and actions are some constructs of a Vuex store.
Sub-Section Number Sub-Section Id Question Shuffling Allowed 5
640653126863 Yes



============================================================
Question Number 118
118

============================================================
 Question Id 640653852449 Question Type MCQ Correct Marks 4.5 Question Label Multiple Choice Question

--- PAGE 16 ---

Consider the following HTML, With Vue 2 CDN attached to it: Filename: index_html
<div id-"app <p>{{ message }}k/p> <button @click-"changelessage" >  Change Message< /button> <button @click-"changeCount" Change Count < /button> <]div>
Filename: scriptjs sscript> new Vue( { el: "#app' data: { message: 'Hello, Vuel count: 0, }, methods : changellessage() { this.message 'Hello, Vue.js!"; }, changecount() { this.countt+; }, }, beforeUpdate() { console.log( "beforeUpdate called"); }, H); </script>
What will be logged to the console When the Change Count button Is clicked?
Options 6406532867199. X 'beforeUpdate called' 6406532867200. Nothing will be logged on the console 6406532867201 . An error will be thrown 6406532867202. 8 'beforeUpdate called' will be logged, followed by 'count updated'



============================================================
Question Number 119
119

============================================================
 Question Id 640653852450 Question Type MCQ Correct Marks 4.5 Question Label Multiple Choice Question

--- PAGE 17 ---

Analyze the given HTML with embedded script.
body > Xdiv id-"status"></div> <div id-"result"></div> <script> function updateStatus(message) { document getElementById( "status ).textContent
message;
function updateResult(message) { document . getElementById( "result") textContent
message;
let promisel new Promise( (resolve, reject)  { setTimeout(() F> { resolve( "Data Loaded") ; }, 1000) ; H);
let promise2 Promise.reject("Network Error );
promisel then( (result) 3> { updateStatus(result);
catch((error) 3> { updateResult(error); H); promise2 catch((error) 7 { updateStatus(error); return Promise.resolve( "Retry Successful");
then( (result) ~ { updateResult(result); H; <[script> [body >
What will be the final state of HTML elements, after all the setTimeout() have finished executing:
Options
#status will be "Data Loaded" and #result will be "Data Save Failed" 6406532867203. X
6406532867204. X #status will be "Network Error" , and #result will be "Retry Successful"
#status will be "Data Loaded' and #result will be "Retry Successful"_
6406532867205.

--- PAGE 18 ---

X #status will be "Network Error" , and #result will be "Data Save Failed"  6406532867206.



============================================================
Question Number 120
120

============================================================
 Question Id 640653852453 Question Type MCQ Correct Marks 4.5 Question Label Multiple Choice Question Consider the following HTML document embedded with Vue CDN and the script file shown below:
Filename: index_html
(div id_"app <main-comp> cnest- compx</nest-comp> <Jmain-comp> <[div>
Filename: script js
let main_comp template: <div style-"border: Ipx solid black; padding: Spx">This is main Component< [div;
let nest_comp template: <div style-"border: Ipx solid black; padding: Spx">This is nested Component< ]div?
const app new Vuel( { components: { "main-comp' main_cOMp , "nest-comp" nest_comp,
H) - smount ( ' #app' )
What will be rendered oh the browser?
Options
This is nested Component This is main Component 6406532867215. X
6406532867216. 8

--- PAGE 19 ---

This is main Component This is nested Component
This is main Component
6406532867217.
This is nested Component 6406532867218. 8
Sub-Section Number Sub-Section Id Question Shuffling Allowed
640653126864 Yes



============================================================
Question Number 121
121

============================================================
 Question Id 640653852455 Question Type MSQ Correct Marks 4.5 Max. Selectable Options 0 Question Label Multiple Select Question

--- PAGE 20 ---

Consider the below Vue component template and script definitions that use Vue router:
Vue component template <template> div> <hl {{ pageAction }}<[hl> <router-link to-"/login V-if_"showLogin" Login</router-link> <router-link to "Iregister V-if= showRegister" Register</router-link> <router-viewxIrouter-view> <Idiv> <Itemplate>
Filename: scriptjs
<script> export default { name : App" datal) { return pageAction: Login or Signup showLogin: true, showRegister: false, }; }, watch: { Sroute.path' () { if (this.froute.path S5 Ilogin' ) { this.showRegister true; this.showLogin false; this-pageAction Login Page } else if (this.froute.path Iregister' ) { this.showRegister false; this-showLogin true; this-pageAction Register Page ; } else { this-pageAction Login or Signup" 3
}, }, }; <Iscript>
Assuming that the corresponding routes are properly configured, what does this component structure accomplish?
Options 6406532867223. As soon as the app is run by a client; it displays a web page with a heading title "Login or Signup" and two navigation links to "Login" and "Register" 6406532867224. It dynamically updates the heading title based on the route and conditionally shows navigation links to "Login" and "Register" 6406532867225. *It has a bug and will throw a runtime error. 6406532867226. The heading title is populated with the value "Login or Signup" when the user opens the app for the first time.

--- PAGE 21 ---

MLP 64065360930
Section Id Section Number : Section type Mandatory or Optional : Number of Questions Number of Questions to be attempted Section Marks Display Number Panel Section Negative Marks Group AII Questions Enable Mark as Answered Mark for Review and Clear Response Section Maximum Duration : Section Minimum Duration : Section Time In : Maximum Instruction Time : Sub-Section Number Sub-Section Id Question Shuffling Allowed
8
Online Mandatory 23 23 50 Yes
No
No
Minutes
640653126865 No



============================================================
Question Number 122
122

============================================================
 Question Id 640653852456 Question Type MCQ Correct Marks 0 Question Label Multiple Choice Question THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL MACHINE LEARNING PRACTICE (COMPUTER BASED EXAM)"
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT, PLS CHECK THE SECTION AT THE TOP FOR THE SUBJECTS REGISTERED BY YOU) Options 6406532867227. YES 6406532867228. 8 NO
Sub-Section Number Sub-Section Id Question Shuffling Allowed 2
640653126866 Yes



============================================================
Question Number 123
123

============================================================
 Question Id 640653852457 Question Type MCQ Correct Marks 3



################################################################################
# FILE: AppDev2.pdf
################################################################################


============================================================
--- PAGE 1 ---

Options
This program generates the output: No joba X 100 fresher jobs 6406531736948.
This program generates the output: 100 fresher jobs No jobs
6406531736949.
This program generates the output: No jobe X 175 6406531736950. fresher jobs
The program terminates due to unhandled exception(s). 6406531736951. *
AppDevz 64065333937
Section Id
Section Number :
Section type Mandatory or Optional : Online
Mandatory
Number of Questions 17
Number of Questions to be attempted 17
Section Marks 50
Display Number Panel : Group AII Questions Yes
No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
64065373955 Sub-Section Id

--- PAGE 2 ---

Question Shuffling Allowed Is Section Default? No
null



============================================================
Question Number 132
132

============================================================
 Question Id 640653521122 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 0
Question Label Multiple Choice Question
THIS IS QUESTION PAPER FOR THE SUBJECT DIPLOMA LEVEL : MODERN APPLICATION
DEVELOPMENT 2"
ARE YOU SURE YOU HAVE TO WRITE EXAM FOR THIS SUBJECT? CROSS CHECK YOUR HALL TICKET TO CONFIRM THE SUBJECTS TO BE WRITTEN:
(IF IT IS NOT THE CORRECT SUBJECT PLS CHECK THE SECTION AT THE TOP FOR THE SUBJECTS REGISTERED BY YOU)
Options
6406531736960. YES
6406531736961 . *NO
Sub-Section Number 2
Sub-Section Id 64065373956
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 133
133

============================================================
 Question Id 640653521126 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 2
Question Label Multiple Choice Question

--- PAGE 3 ---

Fill in code1 & code2, which can be used in Vuex Store t0 update the "below_average" state variable with the objects of those students who have scored less than 55 marks. lconst store= new Vuex_Storel{ state: { student_total:0, students: [
Akshay marks " 52 name "
},
name " 'Vishwajeet marks " 78
}, {
name : 'Sonali'
marks 43
1,
below_average: [ ] },
Godel: { belowAverageStudents(state){ Oedez },
Options
codei: mutations code2- students forEach(student->{ if(student marks 55) below_average push(student)
6406531736974. X
6406531736975. 8

--- PAGE 4 ---

code1- actions code2: state students forEach(student=>{ if(studentmark 55) below_average.toppers push(student)
code1- actions code2- context students forEach(student->{ if(student marks 55) contextbelow average_push(student) 6406531736976. X
codet: mutations code2 state students forEachistudent=>{ if(studentmarks 55) state_below_average-push(student)
6406531736977.



============================================================
Question Number 134
134

============================================================
 Question Id 640653521128 Question Type : MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 2
Question Label Multiple Choice Question
Which of the following statements is false regarding PWAs and SPAs in the context of web?
Options
6406531736982. X A PWA is a web application that can be installed to a device's home screen: 6406531736983. An SPA is a web application that allows a user to interact with the app as usual even when offline.
6406531736984. X A PWA must have service workers installed on the client.
6406531736985. * YouTube is an example of a PWA



============================================================
Question Number 135
135

============================================================
 Question Id 640653521133 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction

--- PAGE 5 ---

Time : 0
Correct Marks : 2
Question Label Multiple Choice Question Consider the below javascript code_ async function custonFetch (url) try console log (url) const res = await fetch (url) if (Ires.ok) { throw new Error( HTTP Error: S{res Status} 1
try {
const data = await res json () console log (data) 1 catch { throw new Error('Data i5 not JSON serializable' )
} catch {
throw new Error ( 'Network Error')
(custonFetch ( 'https: / /example.com/api/users/23') .catch ( (err) => { console.error(err)
Suppose the API URL "https Ilexample comlapilusers/23" throws a 404 error: What will be logged on to the console, except the URL?
Options
6406531737002. *HTTP Error: 404
6406531737003. X Data is notJSON serializable
6406531737004. Network Error
6406531737005. X None of these
Sub-Section Number 3
Sub-Section Id 64065373957
Question Shuffling Allowed Yes
Is Section Default? null

--- PAGE 6 ---




============================================================
Question Number 136
136

============================================================
 Question Id 640653521125 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following Vue application with markup "indexhtml" and javascript file "app js"_
index html:
<div id app Kmy-comp> <template v-slot:first slotProps This is from {{slotProps_ user namel}} template ltemplate>
<template V-slot:default 'slotProps This is from {{slotProps.user name3}} template <ltemplate>
<template v-slot:second slotProps This i5 from {{slotProps user_name2}} template <Itemplate> my-comp> Kldiv> <script Src 'app.js > <Iscript>
app-js:
Vue component( myComp" { template <div> <p> <slot V-bind:user= user" > kIslot> <Ip>
Kp> <slot name <Islot> klp> <Idiv>
"first" V-bind:user-"user" >
data function 0 { return { user 3
namel' name2 name3' "Abhi'$ "Dev 5 "Sonali' 5"
})
const app new Vue( { el "#app"
Options

--- PAGE 7 ---

6406531736970. * This is from template This is from template
6406531736971 . * This is from Abhi's template This is from Devs template This is from Sonali's template
6406531736972. * This is from Abhi's template This is from Sonali's template
This is from Sonali's template This is from Abhi's template 6406531736973.



============================================================
Question Number 137
137

============================================================
 Question Id 640653521130 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the following javascript program, and predict the output; if executed.
var X = 20;
const y = { X : 40 func : function(x) { console.log( "Value is:" J x)
const z = { X : 40 func : () = { console-log( "Value is:" Y-func-call(this)
x)
z.func.applyly)
Options 6406531736990. X Value is: 40
Value is: undefined

--- PAGE 8 ---

6406531736991 . * Value is: 40
Value is: 20
6406531736992. * Value is: 20
Value is: 40
6406531736993. Value is: 20
Value is: undefined



============================================================
Question Number 138
138

============================================================
 Question Id 640653521131 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 3
Question Label Multiple Choice Question Consider the below javascript code, and predict the output, if executed? const runscored (score) score 7 100 2 true false
const teamSelector (run) => {
return new Promise ( (res, rej) 3> { if (runScored (run) ) {
res ('In the team 1
} else {
rej('Out of the team' )
teanSelector (100)
then ( (res) => { console-log (res) H)
catch ( (res) => { console-log (res)
Options
6406531736994. * In the team

--- PAGE 9 ---

6406531736995. Out of the team
6406531736996. X Will throw an error
6406531736997. X None of these



============================================================
Question Number 139
139

============================================================
 Question Id 640653521132 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question Consider the below javascript code; and predict the output; if executed? const proGen (t) = { return new Promise ( (res, rej) => { settimeout ( () = { if (t > 5) { rej('Disqualified' ) } else { res ( ' Qualified')
}, t * 1000)
async function decider() const resl await proGen (3) console log (resl) const resz await proGen (6) console-log (res2) console.log ( ' Decision Over' )
decider () catch ( (data) => { console-log (data)
console-log ( 'Decision Started')
Options
6406531736998. * Decision Started
Qualified

--- PAGE 10 ---

Disqualified Decision Over
6406531736999. X Qualified
Disqualified Decision Over
6406531737000. Decision Started
Qualified Disqualified
6406531737001. X None of these



============================================================
Question Number 140
140

============================================================
 Question Id 640653521134 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question

--- PAGE 11 ---

Consider the below javascript code. async function customFetch (url) { try { console.log (url) const res = await fetch(url) if (Ires.ok) {
throw new Error ( HTTP Error: S{res.status}  )
try { const data = await res.json () console. log (data) } catch {
throw new Error('Data 15 not JSON serializable')
t catch {
throw new Error ( 'Network Error')
X
customFetch ( 'https: / /example.con/api/users/23') catch ( (err) =} console.error (err)
Suppose the API URL "https:Ilexample comlapilusers/23" returns valid HTML output; What will be logged on to console, except the URL?
Options
6406531737006. * HTTP Error: 404
6406531737007. * Data is notJSON serializable
6406531737008. Network Error
6406531737009. X None of these



============================================================
Question Number 141
141

============================================================
 Question Id 640653521135 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3
Question Label Multiple Choice Question

--- PAGE 12 ---

Consider the following Vue app with markup "index_html" and javascript file appjs"
index html:
body <div id-"app router-view  /router-view <div> <script src-"https: / /cdn.jsdelivr net Inpm} /vuel2/dist/vue.js" 'x/script> <script src-"https: / /unpkg - com/ 'vue-routerl3/dist/vue-router-js" </script> <script Src" 'app.js" /script> 4 body
appjs:
template: (div> Hello World </div> } const Error { template: <div> Page Not Found< ]div> } const Profile [ template: {div> {div V-if='user 7 const Home
Name : {{user name} }  State: {{user.state}} (ldiv>
<div v-else>
Unknown User
Adivz
<Idiv>
data () {
return {
users: L
{ id: '1' name: 'Narendra' , state: UP' }, {id: '2' name: Abhishek' state: 'Delhi' },
1

--- PAGE 13 ---

computed: { user() {
this.users.find( (usr) => { return usr.id this.Sroute.params id user
H )
return user
H,
const routes
{ path: '/' component: Home }, { path: Iprofilel:id' component: Profile 1 , { path: component: Error },
new VueRouter ( { const router
routes,
hew Vue ( { el: '#app router.
Suppose the application is running on port 8080. What will be rendered inside router-view for the URL "httpI12Z 001 880Hprofile"?
Options
Page Not Found 6406531737010.
6406531737011. X Name: Narendra, State: UP
6406531737012. * Name: Abhishek, State: Delhi
6406531737013. * Unknown User



============================================================
Question Number 142
142

============================================================
 Question Id 640653521138 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks : 3
Question Label Multiple Choice Question

--- PAGE 14 ---

Consider the following application with markup "index html" and javascript file "app js"_ index_html:
body> (div id= app <router-view < /router-view
Udiv> <script srC= "https: / /cdn.jsdelivr.net/npn/vue@2/dist/vue.js">< /script> <script SrC= "https: / / unpkg.com/ vue-router@3/dist/vue-router.js"></script> <script src-"app.js 'Xlscript> <body
appjs:
template: (div> Hello World < ldiv> const DetailsError { template: <div> Details not found < Idiv> } const PersonalInfo template: (div> Name : {{user?user name: Unknown' } } , State: {[user?user state:'Unknown' } } const Home
<ldiv>
data () {
return [
users: [
{id: '1' , name : Narendra' state: 'UP' }, {id: '2' , name: Abhishek' state: 'Delhi' }
1,
1
Ho
computed: { user() { user this-users-find( (usr) 7> [ return uSr.id this.Sroute.params id H)
return user

--- PAGE 15 ---

},
const ProfessionalInfo E { template: Zdiv> This is professional Info kldiv>
const Profile {
template: Zdiv> <div Welcome User<Idiv> Zdivxrouter-vienx</router-view>< /div>
Kldiv>
const routes
{ path: "/' component: Home },
path: Iprofilel:id' component : Profile, children: [
path: personal' component: PersonalInfo,
J ,
path: professional' component: ProfessionalInfo, }, path: component: DetailsError } ,
},
new VueRouter ( { const router
routes,
new Vue ( { el: #app router,
Suppose the application is running on port 8080. What will be rendered inside the router-view component of div element with ID "app" when a user visits the URL "httpIZLLLLBOBOHprofilel2lpersonal"?
Options
6406531737022. * Welcome User
Name: Unknown, State: Unknown
6406531737023. * Welcome User
Name: Narendra, State: UP
Welcome User 6406531737024.
Name: Abhishek; State: Delhi

--- PAGE 16 ---

6406531737025. X None of these
Sub-Section Number
Sub-Section Id 64065373958
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 143
143

============================================================
 Question Id 640653521124 Question Type : MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 4.5
Question Label Multiple Choice Question

--- PAGE 17 ---

Consider the following Vue application with markup "index html" and javascript file app js". indexhtml:
<div id app <input V-model 'data 1 > KP> Number of refreshes: {{refreshes}} <lp> <button @click do_something 5 Click Me</button> <Idiv <script Src app.js 5 kIscript>
app js:
const a new Vue( { el '#app data { data refreshes }, methods: {
do_ something() { if (isNaN(this-refreshes) ) this-refreshes 0; if (this-data-length % 2) sessionStorage data prefix this-data; sessionStorage refreshes this-refreshes 1 2 + 1; 1 else { sessionStorage-data this data  suffix" sessionStorage-refreshes this-refreshes 2 - 1;
}
}, mounted function 0 { if (sessionStorage-data) { this data suffix sessionStorage-data-slice(1, 5); this refreshes Number(sessionStorage-refreshes) % 3 1;
else { this-data sessionStorage-data prefix this-refreshes Number (sessionStorage.refreshes) % 3 + 1; } if (isNaN(this-refreshes)) this refreshes 2; sessionStorage-data this-data; sessionStorage-refreshes this-refreshes;
say you open the file "indexhtml" in the browser; and enter the text study" in the text box shown (after removing the existing text from the input box, if any) After that, you refresh the page twice What be the text shown in the text input box, and the value of the "refreshes" placeholder; respectively?
Options 6406531736966. *suffixndef; 0
6406531736967. *suffixndef; -1
6406531736968. suffixuffi, 0
6406531736969. * suffixuffi, -1

--- PAGE 18 ---




============================================================
Question Number 144
144

============================================================
 Question Id 640653521129 Question Type MCQ Is Question Mandatory : No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question Consider the following javascript program; and predict the output; if executed.
async function test(x) let a = await nel Promise(r => r(4 && x || 9))-catch(e =} e); let b = await nel Promise((res, rej) =} { if (a > 2) res(8 || a && 5); else rej(5 && a); })  catch(e =} e); console.log(a, b); return (5 && a)
test(7) .then( rej => console.log( "Promise rejected with the ansher res =} console. log( "Promise resolved with the ansher ) .then(data => console.log( "Nel value: data); return "Promise })-catch(e ~ { throw new Error("Error 1") } )-finally(data =} { console.log( "New Value: data); return "15" }) .then(data => console. log( "Nel Value:  data) )  finally(() => console-log( "End of Program"));
rej), res)
Options
6406531736986. 7 8
Promise rejected with the answer 8 New value: undefined
New Value: Promise
New Value: 15
End of Program
6406531736987. * End of Program
7 8
Promise rejected with the answer 7

--- PAGE 19 ---

New value: undefined
New Value: undefined
New Value: Promise
6406531736988. 7 8
Promise rejected with the answer 7 New value: undefined
New Value: undefined
New Value: Promise
End of Program
6406531736989. X 7 8
Promise rejected with the answer 5 New value: undefined
New Value: Promise
New Value: 15
End of Program



============================================================
Question Number 145
145

============================================================
 Question Id 640653521136 Question Type MCQ Is Question Mandatory - No Calculator None Response Time NA Think Time N.A Minimum Instruction Time : 0
Correct Marks 4.5
Question Label Multiple Choice Question

--- PAGE 20 ---

Consider the following Vue app with markup "index html" and javascript file "app:js" . indexhtml:
body> {div id= app <router-view </router-view>
<div> <script SIC= "https: / /cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script> <script S1c= "https: / /unpkg _ com/ 'vue-router@3/dist/vue-router.js" </script> <script Src-"app-js" X 1 'script> </body>
appjs:
{ template: (div> Hello World </div> } const Error = { template: (div> Page Not Found/div> } const Profile = 1 template: <div> {div V-ifz'user'> const Home
Name: {{user.name} } , State: {{user.state}} <ldiv>
(div V-else>
Unknown User
<div> <div>
data () {
return {
users: [
{id: '1' name: 'Narendra' state: 'UP' },
{id: '2' name: 'Abhishek' state: 'Delhi' }
1,
}i

--- PAGE 21 ---

computed: { user () { user = this.users.find ( (usr) => {
return uSr.id == this.Sroute.params id
}
return u5er

}
konst routes = [
{path: component: Home H {path: Iprofilel:id' component: Profile }, { path: component: Error H
new VueRouter ( [ const router
routes,
hew Vue ( { el: '#app router,
Suppose the application is running on port 8080. What will be rendered inside router-view for the URL "http-II12Z 00 1 8080#profilel5"?
Options
6406531737014. * Page Not Found
6406531737015. * Name: Narendra, State: UP
6406531737016. X Name: Abhishek, State: Delhi
6406531737017. Unknown User



============================================================
Question Number 146
146

============================================================
 Question Id 640653521137 Question Type MCQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 4.5
Question Label Multiple Choice Question

--- PAGE 22 ---

Consider the following application with markup "index_html" and javascript file "appjjs" . index html:
body? (div id= app <router-vien </router-viem>
(div> (script SIC= "https: / /cdn.jsdelivr net/npm/ vue@2/dist/vue.js"></script> <script SIC= "https: / /unpkg com/ vue-router@3/dist]vue-router.js 21 'script> <script Src= app.js 'Xlscript> </body>
app js:
template: (div> Hello Horld </div> const DetailsError = { template: (div> Details not found < Idiv> 1 lconst PersonalInfo = { template: (div> Name : {{user?user.name: Unknown' } } , State: {{user?user_ state:'Unknown } } (Idiv> const Home
data () {
return {
users: I
{ id: '1' , name; Narendra ', state: 'UP' }, { id: '2' , name: 'Abhishek' state: 'Delhi' },
1,
},
computed: { user () 1 user this.users.find ( (usr) 3> { return usr id this.Sroute.params.id

--- PAGE 23 ---

return user
},
},
const ProfessionalInfo E { template: Zdiv> This is professional Info Kldiv>
const Profile E { template: Kdiv> <div Helcome Userkldiv>
<divxrouter-vienzklrouter-vienz<Idiv> <ldiv>
const routes { path: "/' [
component: Home },
path: Iprofilel:id' component: Profile, children:
path: personal' component: PersonalInfo, },
path: professional' component: ProfessionalInfo, }, path: component: DetailsError } ,
}
new VueRouter ( { const router
routes,
new Vue ( { el: #app router,
Suppose the application is running on port 8080. What will be rendered inside the router-view component of div element with ID app' when the user visits the URL 'http I/127.0.0 1.8080/#profile/3/personal"?
Options 6406531737018.
Welcome User
Name: Unknown; State: Unknown
6406531737019. * Welcome User
Name: Narendra, State: UP
6406531737020. * Welcome User
Name: Abhishek; State: Delhi

--- PAGE 24 ---

6406531737021 . X None of these
Sub-Section Number : 5
Sub-Section Id 64065373959
Question Shuffling Allowed Is Section Default? Yes
null



============================================================
Question Number 147
147

============================================================
 Question Id 640653521123 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 2 Selectable Option : 0
Question Label Multiple Select Question
Which of the following statement(s) is/are false regarding promise chain in javascript language? Options 6406531736962. X A promise chain may consist of a number of "then" blocks.
"finally" block always comes at the end of the promise chain: 6406531736964. Every "catch" block must always be preceded by a "then" block 6406531736965. * The "finally" block always gets executed, irrespective of the promise outcome: 6406531736963. A
Sub-Section Number
64065373960 Sub-Section Id
Question Shuffling Allowed Yes
Is Section Default? null



============================================================
Question Number 148
148

============================================================
 Question Id 640653521127 Question Type MSQ Is Question Mandatory No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time : 0
Correct Marks 3 Selectable Option : 0
Question Label Multiple Select Question
Which of the following statement(s) is/are true regarding web storage APIs?
Options
The data saved in local storage has no expiration time; unlike session storage 6406531736978.

--- PAGE 25 ---

(except in private browsing): 6406531736979. * Both the local storage and session storage return the same object for site loaded over HTTP and HTTPS.
6406531736980. *The data saved in local storage is synced across the devices: 6406531736981 . The data saved in session storage gets cleared as soon as the page session ends.
MLT
Section Id 64065333938
Section Number : 10
Section type : Mandatory or Optional : Number of Questions Online
Mandatory
15
Number of Questions to be attempted 15
Section Marks 100
Display Number Panel : Yes
Group AII Questions No
Enable Mark as Answered Mark for Review and
Yes
Clear Response
Maximum Instruction Time :
Sub-Section Number
Sub-Section Id 64065373961
Question Shuffling Allowed No
Is Section Default? null



============================================================
Question Number 149
149

============================================================
 Question Id 640653521139 Question Type MCQ Is Question Mandatory - No Calculator None Response Time N.A Think Time N.A Minimum Instruction Time 0
Correct Marks 0
