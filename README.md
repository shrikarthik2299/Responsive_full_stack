# Responsive_full_stack
Responsive_handson_full_stack
*
{
    padding: 0;
    margin: 0;
    
}
header
{
 background-color: #F8F8F8; 
 
}

.header_div1
{
    
  display: flex;
  align-items: center;
  justify-content: space-between;
 

}
img
{
    width: 100%;
}
.links
{
    flex: end;
}

ul

{
    display:flex;
    list-style: none;
    justify-content: space-between;
    gap:50px;
    
}
li
{

    text-align: center;
    font-size: 20px;
    font-weight: 500;
    font-family: Poppins;
}

.container

{
    width:90%;
    margin: 0 auto;
} 

.header_content
{
    display: flex;
    justify-content: space-between;
    gap:40px;
     color:#451A64;
     
    text-align: center;
    font-size: 20px;
    font-weight: 500;
    font-family: Poppins;

} 
.header_div2
{ 
    display: flex;
    align-items: center;
    justify-content: center;
    gap:30px;
    margin: 20px 20px;
}

.sofa1
{

display: flex;
justify-content: space-between;
align-items: center;
margin: 30px 30px;
position: relative;

}

.rectangle1
{
background-color: #FFFFFFD1;

display: flex;
flex-direction: column;
align-items: center;
justify-content: space-around;
gap:30px;


padding: 30px 30px;
}
.Rec1_content
{

text-align: center;
font-size: 36px;
font-weight: 400;
font-family: Poppins;

}



.Rec2_content
{

text-align: center;
font-size: 48px;
font-weight: 600;
font-family: Poppins;
color:#241330;

} 
.calendar
{
    width:10%;
}
.smile
{
    width:10%;
}
.medal
{
    width:10%;
}
.Rec1_BTN
{
 
 background-color:#4B2A63;
 text-align: center;
font-size: 22px;
padding: 10px 18px;
font-weight: 600;
font-family: Poppins;
border: none;
color: #FFFFFF;

}

.why_land_class
{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap:30px;
    
    text-align: center;
font-size: 36px;
font-weight:500;
font-family: Poppins;

} 
.why_land
{
    text-align: center;
}


.gadges

{
 
    display: flex;

   justify-content: space-around;
   gap:100px;
   
}

.total_header
{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap:30px;

}
.cal1_content
{
    text-align: center;
    text-align: center;
font-size: 24px;
font-weight: 400;
font-family: Poppins;

}
.ban_class
{
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap:20px;
}
.menu
{
    display: none;
    
}

.menu_image
{
    width:50%;

}

@media screen and  (max-width:1024px) 
{
    .menu
    {
        display: block;
    }
    .header_content
    {
        display: none;
    } 
    .header_div2
    {
        display: none;
    } 
    .sofa1
    {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
      }
      
}


@media screen and (max-width:320px)
{ 
 

    .rectangle1
    {
      
    
          position: relative;
          top:-200;
    
         width:60%;
    }
    .why_land_class
    {
      position: relative;
      
   top:-240px;
    }
    .Rec1_BTN{
  
        font-size: 18px;

    }
    .Rec1_content
    {
        font-size: 24px;
    }
    .Rec2_content
    {
        font-size: 36px;
    }
   
    
} 

@media screen and (min-width:320px) and (max-width:425px)
 {
    
    .rectangle1
    {
      
    
          position: relative;
          top:-200;
    
         width:60%;
    }
    .why_land_class
    {
      position: relative;
      
   top:-240px;
    }
    .Rec1_BTN{
  
        font-size: 18px;

    }
    .Rec1_content
    {
        font-size: 24px;
    }
    .Rec2_content
    {
        font-size: 36px;
    }
   
}


@media screen and (min-width: 425px) and (max-width:768px) 
{ 

    .rectangle1
    {
      
    
          position: relative;
          top:-200px;
    
         width:60%;
    }
    .why_land_class
    {
      position: relative;
      
   top:-240px;
    }
    .Rec1_BTN{
  
        font-size: 12px;

    }
    .Rec1_content
    {
        font-size: 20px
    }
    .Rec2_content
    {
        font-size: 30px;
    }
   
}

@media screen and (min-width: 768px) and (max-width:991px) {


    .rectangle1
    {
      
    
          position: relative;
          top:-200;
    
         width:80%;
    }
    .why_land_class
    {
      position: relative;
      
   top:-240px;
    }
    .Rec1_BTN{
  
        font-size: 18px;

    }
    .Rec1_content
    {
        font-size: 24px;
    }
    .Rec2_content
    {
        font-size: 36px;
    }
}

@media screen and (min-width: 991px) and (max-width:1024px) 
{ 
    
 
.menu
{
    display: block;
}
.header_content
{
    display: none;
} 
.rectangle1
{
  

      position: relative;
      top:-250px; 
      width: 80%;


}
.why_land_class
{
  position: relative;
  top:-200px;
}


}
@media screen and (min-width: 1024px) and (max-width:1280px) 

{

    .rectangle1
    {
        position: relative;
      left:-90px;
      
    }
 
.li 
{
    font-size:18px;
}
 
.header_content
{
    font-size: 18px;

} 
.Rec1_BTN
{
 
 
font-size: 12px;


}
.why_land_class
{
font-size: 32px;

} 

.Rec1_content
{
    font-size: 20px;
}
.Rec2_content
{
    font-size:24px;
}
.cal1_content
{
    
font-size: 22px;


}
   
   
}

@media screen and (min-device-width: 1280px) and (max-device-width:1366px) 



{
    .rectangle1
    {
        position: relative;
        left:-100px;
        width: 60%;
    }
    

.li 
{
    font-size:20px;
}
 
.header_content
{
    font-size: 20px;

} 
.Rec1_content
{
    font-size: 28px;
}
.Rec2_content
{
    font-size:40px;
}
.Rec1_BTN
{
 
 
font-size: 20px;


}
.why_land_class
{
font-size: 36px;

} 

.cal1_content
{
    
font-size: 24px;


}
   
}


@media screen and (min-width: 1366px) and (max-width:1400px) {
    
    .rectangle1
    {
        position: relative;
        left:-150px;
        width: 70%;
    }
    

.li 
{
    font-size:20px;
}
 
.header_content
{
    font-size: 20px;

} 
.Rec1_content
{
    font-size: 28px;
}
.Rec2_content
{
    font-size:40px;
}
.Rec1_BTN
{
 
 
font-size: 20px;


}
.why_land_class
{
font-size: 36px;

} 

.cal1_content
{
    
font-size: 24px;


}
   

}  

@media screen and (min-width: 1400px) and (max-width:1440px) 
{ 
   

    .rectangle1
    {
        position: relative;
        left:-150px;
        width: 70%;
    }
    

.li 
{
    font-size:20px;
}
 
.header_content
{
    font-size: 20px;

} 
.Rec1_content
{
    font-size: 28px;
}
.Rec2_content
{
    font-size:40px;
}
.Rec1_BTN
{
 
 
font-size: 20px;


}
.why_land_class
{
font-size: 36px;

} 

.cal1_content
{
    
font-size: 24px;


}
   

}
@media screen and (min-width: 1440px) and (max-width:1920px)
{


   
    .rectangle1
    {
        position: relative;
        left:-120px;
        width: 80%;
    }
    

.li 
{
    font-size:20px;
}
 
.header_content
{
    font-size: 20px;

} 
.Rec1_content
{
    font-size: 28px;
}
.Rec2_content
{
    font-size:40px;
}
.Rec1_BTN
{
 
 
font-size: 20px;


}
.why_land_class
{
font-size: 36px;

} 

.cal1_content
{
    
font-size: 24px;


}
   

}

