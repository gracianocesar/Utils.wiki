**Problema 1 - Não foi possível estabelecer uma relação de confiança para o canal protegido SSL/TLS...**

Solução: No Global.asax.cs em Application_Star adicione a seguinte linha:
System.Net.ServicePointManager.ServerCertificateValidationCallback += new System.Net.Security.RemoteCertificateValidationCallback(delegate { return true; });

**Problema 2 - kill process in sql server. pay attention**

SELECT * FROM SYS.SYSPROCESSES WHERE BLOCKED <> 0

SELECT conn.session_id, host_name,host_process_id, program_name,
    nt_domain, login_name, connect_time, last_request_end_time 
FROM sys.dm_exec_sessions AS sess
JOIN sys.dm_exec_connections AS conn
   ON sess.session_id = conn.session_id;

   KILL 51;  
GO 
