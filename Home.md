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

**Problema 3 - Erro ao exportar para pdf no reportviewer**

https://stackoverflow.com/questions/9492677/asp-net-session-has-expired-or-could-not-be-found-because-the-session-session


I'm using report viewer 11.0.0; in your web config on system.web section, put the next configuration:

<sessionState timeout ="120" mode="InProc" cookieless="false" />
When you are generating the report (C# code bellow) in the reportviewer object change the KeepSessionAlive property to false and the AsynkRendering property to false, and that's all

        this.rvReporte.KeepSessionAlive = false;
        this.rvReporte.AsyncRendering = false;
(rvReporte) is a ReportViewer control located on my asp.net Form This solution work for me, i hope that work for other people.

Regards