# Ex.05 Complex Problem: Restaurant Website
## Date: 1.12.26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
    <head>
        <title>DORAEMON'S CAFE</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        <h1>DORAEMON'S CAFE</h1>
        <nav>
            <a href="home.html">HOME</a>
            <a href="EX5.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav><br><br>
        <div class="home">
            <div class="image">
                <img src="home_page.jpeg" width="500" height="750">
            </div>
            <div class="introduction">
                <h2>TASTE OF CHOCOLATE</h2>
                <p><b>Rich, dark and melt-in-your-mouth chocolate that feels like a warm hug.</b></p>
                <p><b>Deep cocoa flavour, soft inside, with a little sweetness that stays on your tongue.</b></p>
                <p><b>Warm, gooey chocolate that melts slowly and makes you close your eyes.</b></p>
                <p><b>"Pure chocolate bliss - rich, soft & unforgettable."</b></p>
                <br><br><br>
            </div>
        </div>
        <footer>
            &copy Sreenidhi S.S(26013042)
        </footer>   
    </body>
</html>

home.css

body
{
    margin=0;
    padding: 20px;
}
nav
{
    position: fixed;
    text-align: center;
    gap: 20px;
    top: 0;
    left: 0;
    right: 0;
    width: 100%;
    padding: 10px;
}
nav a
{
    text-decoration: none;
    font-size: 18px;
    gap:20px;

}
h1
{
    font-size: 40px;
    text-align: center;
    color: blueviolet;
}
.home
{
    display: flex;
    align-items: center;
    justify-content: space-around;
    font-size: 30px;
    
}
.image
{
     
}
.introduction
{
    text-align: center;
}
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    background-color: rgb(123, 26, 119);
    width:100%;
    color: red;   
}
menu.html

<html>
    <head>
        <title>menu</title>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <h1>MENU</h1>
        <nav>
            <a href="home.html">HOME</a>
            <a href="EX5.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav><br><br><br>
        <div class="menu">
        <div class="brownie">
        <img src="brownie.jpeg" width="300" height="400">
        <h2>brownie</h2>
        <h3>Price:₹250</h3>
        </div>
        <div class="icecream">
            <img src="icecream.jpeg" width="300" height="400">
            <h3>icecream</h3>
            <h4>Price:₹200</h4>
        </div>
        <div class="pudding">
            <img src="pudding.jpeg" width="300" height="400">
            <h3>pudding</h3>
            <h4>Price:₹150</h4>

        </div>
        <div class="croissant">
            <img src="croissant.jpeg" width="300" height="400">
            <h3>croissant</h3>
            <h4>Price:₹199</h4>
            
        </div>
        <div class="droyaki">
            <img src="droyaki.jpeg" width="300" height="400">
            <h3>droyaki</h3>
            <h4>Price:₹300</h4>
        </div>
        <footer>
            &copy Sreenidhi S.S(26013042)
        </footer> 
        
</html>

menu.css

body
{
  
    background-image:url("bg.jpeg");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}
h1
{
    text-align: center;
    color: aqua;
    
}
nav
{
    position:fixed;
    text-align:right;
    gap:30px;
    top:0;
    left:0;
    width:90%;
    padding:8px;
    right:0;
}
nav a
{
    color:aquamarine;
    gap:25px;
    font-size: 15px;
    text-decoration: underline;
}
.menu
{
    display:flex;
    flex-wrap:wrap;
    justify-content:space-evenly;
    width:95%;
    margin-left:20px;
    flex-direction:row;
}
.menu img
{
    border-style: dotted;
    border-radius: 34px;
    width:180px;
    height:220px;
}
.brownie
{
    border-style: dotted;
    border-radius: 24px;
    color:blanchedalmond;
    text-align: center;
}
.icecream
{
    border-style: dotted;
    border-radius: 24px;
    color:blanchedalmond;
    text-align: center;
}
.pudding
{
    border-style: dotted;
    border-radius: 24px;
    color:blanchedalmond; 
    text-align: center; 
}
.croissant
{
   border-style: dotted;
   border-radius: 24px;
   color:blanchedalmond; 
   text-align: center; 
 
}
.droyaki
{
    border-style: dotted;
    border-radius: 24px;
    color:blanchedalmond; 
    text-align: center; 
 
}   
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    background-color: rgb(123, 26, 119);
    width:100%;
    color: red;   
}

admin.html

<html>
    <head>
        <title>DORAEMON'S CAFE</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
        <h1>ADMINISTRATION TEAM</h1>
        <nav>
            <a href="home.html">HOME</a>
            <a href="EX5.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav><br><br><br>
        
        <div class="admin">
            <div class="ceo">
                <img src="CEO.jpeg" width="150" height="250">
                <h2>SREENIDHI</h2>
                <h3>26013042</h3>
                <h2>CEO</h2>
            </div>
            <div class="Marketing_Manager">
                <img src="Marketing_Manager.jpeg" width="150" height="250">
                <h2>MR.DORAEMON</h2>
                <h3>Marketing_Manager</h3>
            </div>
            <div class="Operating_Manager">
                <img src="Operating_Manager.jpeg"width="150" height="250">
                <h2>MR.NOBI</h2>
                <h3>Operation_Manager</h3>
            </div>
            <div class="HR">
                <img src="HR.jpeg"width="150" height="250">
                <h2>MR.HATTORI</h2>
                <h3>HR_Manager</h3>
            </div>
            <div class="EC">
                <img src="EC.jpeg"width="150" height="250">
                <h2>miss.Shizuka</h2>
                <h3>Executive_Chef</h3>
            </div>
            <div class="CS">
                <img src="CS.jpeg"width="150" height="250">
                <h2>miss.doremi</h2>
                <h3>Customer_service_manager</h3>
            </div>
            <footer>
                &copy SREENIDHI S.S(26013042)
            </footer>
        </body>
</html>

admin.css

body{
    margin:0;
    padding:20px;
    align-items: center;
    background-color: aqua;
}
nav{
    position: fixed;
    text-align: center;
    top:0;
    left:0;
    right:0;
    width:100%;
    padding:10px;
}
nav a
{
    text-align: center;
    color: blue;
    text-decoration: none;
    font-size: medium;
}
h1{
    text-align: center;
    color: rgb(255, 0, 140);
    font-weight: 100;
    margin-top:70px;

}
.admin
{
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    height: 200px;
}
.admin img
{
    border-style: solid;
   height: 200px;
   width:170px

}
.ceo
{
    border-style: solid;
    border-radius: 20px;
}
.Marketing_Manager
{
    border-style: solid;
    border-radius: 20px;
}
.Operating_Manager
{
   border-style: solid;
    border-radius: 20px; 
}
.HR
{
    border-style: solid;
    border-radius: 20px;
}
.EC 
{
    border-style: solid;
    border-radius: 20px;
}
.CS
{
    border-style: solid;
    border-radius: 20px;
}
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    background-color: rgb(123, 26, 119);
    width:100%;
    color: red;   
}


contact.html

<html>
    <head>
        <title>DORAEMON'S CAFE</title>
        <link href="contact.css" rel="stylesheet"
    </head>
    <body>
        <h1>CONTACT US</h1>
        <nav>
            <a href="home.html">HOME</a>
            <a href="EX5.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav><br><br><br>
        <img src="bg.jpeg" width="500" height="600" align="right">
        <div class="contact">
            <div class="add">
                <h2>VISIT US AT:</h2>
                <b>DORAEMON'S CAFE</b>
                <p>123 Main Street,
                Springfield, IL 62701, USA</p><br><br>
                <p>Chennai</p><br><br>
                <b>INDIA</b><br><br>

            </div>
            <div class="email">
                <a href="MAIL_TO:sreenidhi032009@gmail.com"</a>
            </div>
            <div class="no.">
                <h3>phone_no.</h3>
                <h2>0987654321</h2>
            </div>
            <footer>
                &copy SREENIDHI(26013042)
            </footer>
        </div>
    </body>
</html>

contact.css

body{
    background-color: aquamarine;
    padding:20px;
    align-items:center;
}
nav
{
    position: fixed;
    background-color: antiquewhite;
    text-align: right;
    top:0;
    right: 0;
    width:100%;
    padding:3px;

}
nav a
{
    text-decoration: none;
    font-size: medium;
    gap: 25px;
}
h1{
    text-align: center;
    font-size: 80px;
}
img{
   text-align: right;
   top:10px;
   width: 67%; 

}
.contact

{
    text-align: left;
    color:palevioletred;

}
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    background-color: rgb(123, 26, 119);
    width:100%;
    color: red;   
}
```




## OUTPUT:
HOME PAGE 

![alt text](image.png)

MENU PAGE

![alt text](image-1.png)

ADMIN PAGE

![alt text](image-2.png)

CONTACT PAGE

![alt text](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
