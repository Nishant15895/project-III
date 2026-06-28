```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="todo.css">
</head>
<body>
    <div class="box">   
        <div class = search_bar>
            <input type="text" id="text">
            <button id="button"> add </button>
        </div>
        <div class="data">
            
        </div>
    </div>
    <script src="todo.js"></script>
</body>
</html>
```
``` css
*{
    margin: 0;
    padding: 0;
}
html, body{
    height: 100%;
    width: 100%;
    font-family: 'Courier New', Courier, monospace;
}
.box {
    margin: 100px auto 0 auto;
    display: flex;
    flex-direction: column;
    align-items: center; 
    width: 50%;
    border: 3px solid #ccc;
}
.search_bar{
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100px;
}
.search_bar input{
    height: 50%;
    width: 70%;
    border-radius: 5px;
    border: 0px solid #ccc;
    background-color: #e7dbdb;
    font-size: 30px;
    margin-right: 30px;
}
.search_bar input:focus{
    outline: none;
}
.search_bar button{
    height: 50px;
    width: 70px;
    font-size: medium;
    border: 0px;
    border-radius: 5px;
}
.search_bar button:hover{
    background-color: #e3d3d3;
    cursor: pointer;
}
.data{
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 70%;
    justify-content: center;
    background-color: #e1d6d6;
    margin-bottom: 50px;
}
.displayit {
    display: flex;
    justify-content: space-between;
    align-items: center; 
    width: 90%;
    background-color: #ffffff;
    margin: 8px 0;
    padding: 12px 20px;
    border-radius: 6px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
    box-sizing: border-box;
}
.displayit span {
    font-size: 20px;
    color: #333333;
}

.displayit .button {
    height: auto;
    width: auto;
    padding: 5px 12px;
    background-color: #ff5252;
    color: white;
    font-weight: bold;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
}

.displayit .button:hover {
    background-color: #e04040; 
}
```
``` js
let array = [];
let savedData = localStorage.getItem("data_stream");
if(savedData){
    array = JSON.parse(savedData);
    display();
}
function getText(){
    let inner_text = document.querySelector("#text");
    if (inner_text.value.trim() !== "") {
        array.push(inner_text.value);
        inner_text.value = "";
        localStorage.setItem("data_stream", JSON.stringify(array));
        display();
    }
}
function display(){
    let x = document.querySelector(".data");
    x.innerHTML = "";
    let htmlc = ""
    array.forEach(function(item, index){
        htmlc += `
            <div class="displayit">
                <span> ${item} </span>
                <button class="button" onclick = "deleteElm(${index})">X</button>
            </div>
        `;
    });
    x.innerHTML = htmlc;
}
function deleteElm(index){
    array.splice(index, 1);
    localStorage.setItem("data_stream", JSON.stringify(array));
    display();
}
let btn = document.querySelector("#button");
btn.addEventListener("click", function(){
    getText();
});
```
