**user table**
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">email</th>
    <th class="tg-031e">name</th>
    <th class="tg-031e">avatar</th>
    <th class="tg-031e">job</th>
    <th class="tg-031e">location</th>
    <th class="tg-031e">about</th>
  </tr>
  <tr>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">TEXT</td>
  </tr>
</table>

* The email property is the primary key
* The name property cannot be empty

**post table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-031e">phase</th>
    <th class="tg-031e">title</th>
    <th class="tg-yw4l">message</th>
    <th class="tg-yw4l">sentiment</th>
    <th class="tg-yw4l">helpful</th>
    <th class="tg-2cdi">unhelpful</th>
    <th class="tg-2cdi">flag</th>
    <th class="tg-2cdi">favorites</th>
    <th class="tg-2cdi">anon</th>
    <th class="tg-2cdi">edited</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">TEXT</td>
    <td class="tg-yw4l">INTEGER</td>
    <td class="tg-yw4l">INTEGER</td>
    <td class="tg-yw4l">INTEGER</td>
    <td class="tg-2cdi">INTEGER</td>
    <td class="tg-2cdi">INTEGER</td>
    <td class="tg-2cdi">BOOLEAN</td>
    <td class="tg-2cdi">BOOLEAN</td>
  </tr>
</table>

* The id property is the primary key and automatically increments for each post
* The title property cannot be null
* The message property cannot be null
* The sentiment property cannot be null
* The helpful property cannot be null
* The unhelpful property cannot be null
* The flag property cannot be null
* The favorites property cannot be null
* The anon property cannot be null
* The edited property cannot be null

**sentiment table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-031e">helpfulness</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-031e">BOOLEAN</td>
  </tr>
</table>

* The id property is the primary key and automatically increments for each post
* The helpfulness property can be null

**favorites table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-yw4l">favorites</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-yw4l">BOOLEAN</td>
  </tr>
</table>

* The id property is the primary key and automatically increments for each post
* The favorite property can be null

**flags table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-yw4l">flag</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-yw4l">BOOLEAN</td>
  </tr>
</table>

* The id property is the primary key and automatically increments for each post
* The flag property can be null