<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:5.8138in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:5.8138in'>

<h1 style='margin:0in;font-family:Calibri;font-size:16.0pt;color:#1E4E79'><span
style='font-weight:bold'>Step 1) Set hostname and add entries in the hosts file</span></h1>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt;color:#78230C'><span
style='font-weight:bold'>On the Master node</span></p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>$ hostnamectl
set-hostname &quot;k8smaster.example.net&quot;</p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>$ exec bash or<span
style='mso-spacerun:yes'>  </span>$ bash -l</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt;color:#78230C'><span
style='font-weight:bold'>On the worker nodes</span></p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>$ hostnamectl
set-hostname &quot;k8sworker1.example.net&quot;<span
style='mso-spacerun:yes'>   </span><span style='color:#538135'># 1st worker
node</span></p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>$ hostnamectl
set-hostname &quot;k8sworker2.example.net&quot;<span
style='mso-spacerun:yes'>   </span><span style='color:#538135'># 2nd worker
node</span></p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>$ exec bash or<span
style='mso-spacerun:yes'>  </span>$ bash -l</p>

<p style='margin:0in;font-family:Calibri;font-size:12.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:14.0pt;color:#78230C'><span
style='font-weight:bold'>Add the following entries in /etc/hosts file on each
node</span></p>

<div style='direction:ltr'>



192.168.X.10 | k8smaster
-- | --
192.168.X.X | k8sworker1
192.168.X.X | k8sworker2



</div>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>
