This section will contain:
- the strategy on test automation: what should be run when and where
  - minor release
    - DEV: pipeline test set
    - DLV: smoke test set
    - ACC: smoke test set
  - major release: 
    - DEV: pipeline test set
    - DLV: full regression test set
    - ACC: smoke test set
- an overview of the actual test automation per asset 
- an overview of what is available where and what can run where


## Strategy Delivery and Acceptance environment
Apps moving to ASE infrastructure are are also because of the infrastructure restricted to what can be tested where, see belows overviews.

**Delivery environment**
![image.png](/.attachments/image-63d58edd-b98a-4189-a378-bbc3a60e828f.png)
<TABLE  border=0  cellpadding=0  cellspacing=0  width=784 style="border-collapse:
 collapse;width:588pt">
 <COL  width=307 style="width:230pt"/>
 <COL  width=477 style="width:358pt"/>
 <TR style="height:9.62pt">
  <TD  height=13  class=oa1  width=307 style="height:9.62pt;width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1</SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri"> Azure hosted karate test</SPAN></P>
  </TD>
  <TD  class=oa1  width=477 style="width:358pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2</SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri"> Local hosted karate test, via
  azure VPN connection</SPAN></P>
  </TD>
 </TR>
 <TR>
  <TD  class=oa1  width=307 style="width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1a </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">UI via staging</SPAN></P>
  </TD>
  <TD  class=oa1  width=477 style="width:358pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2a </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">UI via staging</SPAN></P>
  </TD>
 </TR>
 <TR style="height:9.46pt">
  <TD  height=13  class=oa1  width=307 style="height:9.46pt;width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1b </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">BFF via staging</SPAN></P>
  </TD>
  <TD  class=oa1  width=477 style="width:358pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2b </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">BFF via staging</SPAN></P>
  </TD>
 </TR>
 <TR>
  <TD  class=oa1  width=307 style="width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1c </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">API backend via staging</SPAN></P>
  </TD>
  <TD  class=oa1  width=477 style="width:358pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2c </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">API backend via staging</SPAN></P>
  </TD>
 </TR>
</TABLE>

**Acceptance and Production environment**
![image.png](/.attachments/image-96a9d250-e56c-4ec1-b261-b09cea9fdd43.png)
<TABLE  border=0  cellpadding=0  cellspacing=0  width=770 style="border-collapse:
 collapse;width:578pt">
 <COL  width=306 style="width:230pt"/>
 <COL  width=464 style="width:348pt"/>
 <TR style="height:12.26pt">
  <TD  height=16  class=oa1  width=306 style="height:12.26pt;width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1</SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri"> Azure hosted karate test via</SPAN></P>
  </TD>
  <TD  class=oa1  width=464 style="width:348pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2</SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri"> Local hosted karate test</SPAN><S><SPAN style="font-size:14.0pt;font-family:
  Calibri">, via azure VPN connection</SPAN></S></P>
  </TD>
 </TR>
 <TR>
  <TD  class=oa1  width=306 style="width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1a </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">UI </SPAN><S><SPAN style="font-size:14.0pt;font-family:Calibri">via
  staging</SPAN></S></P>
  </TD>
  <TD  class=oa1  width=464 style="width:348pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2a </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">UI </SPAN><S><SPAN style="font-size:14.0pt;font-family:Calibri">via
  staging</SPAN></S></P>
  </TD>
 </TR>
 <TR style="height:9.46pt">
  <TD  height=13  class=oa1  width=306 style="height:9.46pt;width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">1b </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">BFF </SPAN><S><SPAN style="font-size:14.0pt;font-family:Calibri">via
  staging</SPAN></S></P>
  </TD>
  <TD  class=oa1  width=464 style="width:348pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2b </SPAN><SPAN style="font-size:
  14.0pt;font-family:Calibri">BFF </SPAN><S><SPAN style="font-size:14.0pt;font-family:Calibri">via
  staging</SPAN></S></P>
  </TD>
 </TR>
 <TR>
  <TD  class=oa1  width=306 style="width:230pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><S><SPAN style="font-size:14.0pt;font-family:Calibri;color:red;vertical-align:baseline">1c </SPAN></S><S><SPAN style="font-size:14.0pt;font-family:Calibri;vertical-align:baseline">API backend </SPAN></S><S><SPAN style="font-size:14.0pt;font-family:
  Calibri">via </SPAN></S><S><SPAN style="font-size:14.0pt;font-family:Calibri;vertical-align:baseline">staging</SPAN></S></P>
  </TD>
  <TD  class=oa1  width=464 style="width:348pt">
  <P style="margin-top:0pt;margin-bottom:0pt;margin-left:0in;text-align:left"><S><SPAN style="font-size:14.0pt;font-family:Calibri;color:red">2c
  </SPAN></S><S><SPAN style="font-size:14.0pt;font-family:Calibri">API backend via staging</SPAN></S></P>
  </TD>
 </TR>
</TABLE>


























































