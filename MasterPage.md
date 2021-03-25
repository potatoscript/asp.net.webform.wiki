1. Create Master Page via right click on the project name
   ->Add->New Item->Visual C#->Web->**Web Forms Master Page**
2. Name with .Master extension -> Add ->
```aspx
<%@ Master Language="C#" AutoEventWireup="false" CodeBehind="MasterPage.Master.cs" Inherits="myProject.MasterPage" %>
<!DOCTYPE html>
<!--
    All HTML documents must start with a <!DOCTYPE> declaration.
    The declaration is an "information" to the browser about what document type to expect.
-->
<html>
<head>
    <title>My MasterPage</title>
    <asp:ContentPlaceHolder ID="head" runat="server">
       <meta charset="utf-8" />
       <link rel="stylesheet" href="../css/masterpage.css?v=1" />
       <link rel="stylesheet" href="../css/jquery-ui.css"/>
       <script type="text/javascript" src="../js/jquery-3.4.1.js"></script>
       <script type="text/javascript" src="../js/jquery-ui.js"></script>
       <script type="text/javascript" src="../js/masterpage.js?v=1"></script>
    </asp:ContentPlaceHolder>
</head>
<body style="margin-left:10px">     
    <form id="form1" runat="server"> 
        <div id="main" style="width:97%">
            <a href="page1.aspx" target="_self">Page 1</a>
            <a href="page2.aspx" target="_self">Page 2</a>
            <asp:ContentPlaceHolder ID="MainContent1" runat="server">
            </asp:ContentPlaceHolder>
        </div>
    </form>
</body>
</html>
```
3. Refer our MasterPage.Master to the **default.aspx**
```aspx
<%@ Page Title="" Language="C#" MasterPageFile="~/MasterPage.Master" AutoEventWireup="true" CodeBehind="Default.aspx.cs" Inherits="myProject.Default" %>

<asp:Content ID="Content" ContentPlaceHolderID="MainContent1" runat="server">
    
</asp:Content>
```
4. Create a Web Form (and name it as page1.aspx) with MasterPage via right click on the project name
   ->Add->New Item->Visual C#->Web->**Web Form with Master Page**
```aspx
<%@ Page Title="" Language="C#" MasterPageFile="~/MasterPage.Master" AutoEventWireup="true" CodeBehind="page1.aspx.cs" Inherits="myProject.Help" %>
<asp:Content ID="Content1" ContentPlaceHolderID="MainContent1" runat="server">
    This is Page 1
</asp:Content>
```