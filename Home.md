**Problema 1 - Não foi possível estabelecer uma relação de confiança para o canal protegido SSL/TLS...**

Solução: No Global.asax.cs em Application_Star adicione a seguinte linha:
System.Net.ServicePointManager.ServerCertificateValidationCallback += new System.Net.Security.RemoteCertificateValidationCallback(delegate { return true; });