1. Create an object in aspx
```aspx
<asp:GridView ID="GridView2" runat="server" CellPadding="1" Font-Size="XX-Small" 
             EditRowStyle-BorderStyle="None" BorderWidth="0px" 
             BorderStyle="None" BorderColor="Transparent" ForeColor="Transparent" 
             GridLines="None" AutoGenerateColumns="False">
                 <AlternatingRowStyle BorderStyle="None" BackColor="Transparent" />
                 <Columns>
                     <asp:BoundField DataField="input_date" HeaderText="Date" />
                     <asp:BoundField DataField="wc" HeaderText="WC" />
                     
                     <asp:BoundField DataField="shift" HeaderText="Shift" />
                     <asp:BoundField DataField="work_time" HeaderText="Work Time" />
                     <asp:BoundField DataField="cav" HeaderText="Cav" />
                     
                 </Columns>
                 <EditRowStyle BackColor="Transparent" BorderStyle="None"/>
                 <FooterStyle BackColor="Transparent" Font-Bold="True" ForeColor="Transparent" BorderStyle="None"/>
                 <HeaderStyle BackColor="Transparent" Font-Bold="True" ForeColor="Transparent" BorderStyle="None"/>
                 <PagerStyle BackColor="Transparent" ForeColor="Transparent" HorizontalAlign="Center" BorderStyle="None"/>
                 <RowStyle BackColor="Transparent" BorderStyle="None"/>
                 <SelectedRowStyle BackColor="Transparent" Font-Bold="True" ForeColor="Transparent" BorderStyle="None"/>
                 <SortedAscendingCellStyle BackColor="Transparent" BorderColor="Transparent" BorderStyle="None"/>
                 <SortedAscendingHeaderStyle BackColor="Transparent" BorderColor="Transparent" BorderStyle="None"/>
                 <SortedDescendingCellStyle BackColor="Transparent" BorderColor="Transparent" BorderStyle="None"/>
                 <SortedDescendingHeaderStyle BackColor="Transparent" BorderColor="Transparent" BorderStyle="None"/>
          
   </asp:GridView>
```
2. Create Database in Model
```c#
public mReadResult()
{
            InputResult _ = (InputResult)Session["inputResult"];
            Input __ = (Input)Session["input"];
            string sql = "SELECT " +
                "input_date, " +
                "shift," +
                "wc," +
                "cav," +
                "cycle1," +
                "ct," +
                "work_time," +
                "cure_qty," +
                "trim_qty," +
                "total_down_time," +
                "avr_cyc_hrs," +
                "cycle_ct," +
                "ptr," +
                "min_lost_time," +
                "unknown_loss_time," +
                "no_plan" +//56
                " FROM td_ptr ";
            sql += " WHERE input_date = '" + __.InputDate.Text + "' ";
            sql += " Order By input_date,td_ptr_id ";

            _Server s2 = new _Server();
            NpgsqlConnection conn2 = new NpgsqlConnection(s2._database);
            conn2.Open();
            NpgsqlCommand query2 = new NpgsqlCommand(sql, conn2);
            NpgsqlDataReader dr2 = query2.ExecuteReader();
            _.GridView2.DataSource = dr2;
            _.GridView2.DataBind();
            conn2.Close();

        }
```
3. Create Excel Method
```c#
protected void DataExcel(object sender, EventArgs e)
        {
            Response.ClearContent();
            Response.AppendHeader("content-disposition", "attachment; filename = Used Machine Ratio.xls");
            Response.ContentType = "application/excel";
            StringWriter stringWriter = new StringWriter();
            HtmlTextWriter htmlTextWriter = new HtmlTextWriter(stringWriter);

            //styling
            GridView2.HeaderRow.Style.Add("background-color", "#FFFFFF");
            foreach (TableCell tablecell in GridView2.HeaderRow.Cells)
            {
                tablecell.Style["background-color"] = "#507CD1";
                tablecell.Style["border"] = "1px solid white";
                tablecell.Style["text-align"] = "center";
                tablecell.Style["color"] = "white";
                tablecell.Style["font-size"] = "25px";
            }
            foreach (GridViewRow gridViewRow in GridView2.Rows)
            {
                gridViewRow.BackColor = System.Drawing.Color.White;
                foreach (TableCell gridViewRowTableCell in gridViewRow.Cells)
                {
                    gridViewRowTableCell.Style["background-color"] = "#EFF3FB";
                    gridViewRowTableCell.Style["border"] = "1px solid #060606";
                    gridViewRowTableCell.Style["text-align"] = "center";
                    gridViewRowTableCell.Style["color"] = "black";
                    gridViewRowTableCell.Style["font-size"] = "25px";

                }
            }

            GridView2.RenderControl(htmlTextWriter);
            Response.Write(stringWriter.ToString());
            Response.End();
        }
```
- To Avoid `GridView must be placed inside a form tag with runat=“server” even after the GridView is within a form tag`<br>
  You are calling GridView.RenderControl(htmlTextWriter), hence the page raises an exception that <br>
  a Server-Control was rendered outside of a Form.
```c#
///you need this 
public override void VerifyRenderingInServerForm(Control control)
{
}
```







