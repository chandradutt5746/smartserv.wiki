------------------------------select file page on html------------------------------

<form action="C:\Users\chandradutt patel\Desktop\Practice\data structures\smartserv\selectfile2.html">
    <a>select file only json and csv</a><br>
    <input type="file" id="myFile" name="filename" accept=".csv, .json" accept=".json"><br>
    <input type="submit" ><br>
    <link>
    <a>file type only supported is .csv and .json</a>

    
  </form>

-------------------------------select specify file format HTML page------------------------------
<html>
    <title>specify the file type</title>
    <body><center>
        <form action="C:\Users\chandradutt patel\Desktop\Practice\data structures\smartserv\selectfile3.html">
        specify format<br><br>
        file type:- <label for="file">Choose a file type:</label>

        <select name="file" id="file">
          <option value=".csv">.csv</option>
          <option value=".json">.json</option>
        </select>

        <br><br>
        character encoding :- <label for="encoding">Choose a file type encoding:</label>
        <select name="encoding" id="encoding">
            <option value="utf-8">utf-8</option>
            <option value="UTF-16">UTF-16</option>
            <option value="UTF-32">UTF-32</option>
          </select>

        <br><br>
        Has Header:- <input type="checkbox"/>
        <input type="submit"/>
    </center>
    </form>
    </body>
</html>

--------------------------html file of select multiple objects and transfer to other side------------------------
<html>
    <title>select file 3</title>
    
    <body>
        Display Handling:-<br>
        select the field to be display<br>
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>
<section class="container">
    <div>
        <select id="leftValues" size="5" multiple></select>
    </div>
    <div>
        <input type="button" id="btnLeft" value="&lt;&lt;" />
        <input type="button" id="btnRight" value="&gt;&gt;" />
    </div>
    <div>
        <select id="rightValues" size="4" multiple>
            <option>1</option>
            <option>2</option>
            <option>3</option>
        </select>
        <div>
            <input type="text" id="txtRight" />
        </div>
    </div>
</section>
    </body>
</html>
---------------css file-------------------
SELECT, INPUT[type="text"] {
    width: 160px;
    box-sizing: border-box;
}
SECTION {
    padding: 8px;
    background-color: #f0f0f0;
    overflow: auto;
}
SECTION > DIV {
    float: left;
    padding: 4px;
}
SECTION > DIV + DIV {
    width: 40px;
    text-align: center;
}

---------------------javascript file------------------------
$("#btnLeft").click(function () {
    var selectedItem = $("#rightValues option:selected");
    $("#leftValues").append(selectedItem);
});

$("#btnRight").click(function () {
    var selectedItem = $("#leftValues option:selected");
    $("#rightValues").append(selectedItem);
});

$("#rightValues").change(function () {
    var selectedItem = $("#rightValues option:selected");
    $("#txtRight").val(selectedItem.text());
});