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

**Problema 4 - Alterar SA do sql server express**
https://www.profissionaisti.com.br/2014/05/alterando-a-senha-do-usuario-sa-sql-server-por-linha-de-comando/

O primeiro passo a fazer é acessar o Prompt de Comando em modo administrativo.
Pelo Windows 7, no menu Iniciar > Todos os Programas > Acessórios, clique com o botão direito do mouse em cima de Prompt de Comando e depois clique em Executar como administrador como mostra a tela a seguir.

Já na tela do Prompt de Comando, digite o comando sqlcmd -S WIN7-BASETESTE\SQLEXPRESS, no caso aqui o comando sqlcmd é para acessar o SQL via linha de comando, a instrução -S se refere para acessar o SQL Server e WIN7-BASETESTE\SQLEXPRESS é o nome do servidor SQL que está sendo utilizado aqui.

Para alteramos a senha do usuário sa, iremos digitar a seguinte instrução: sp_password @old = null, @new = ‘123456’, @loginame = ‘sa’, onde sp_password é o comando para identificar a tabela das senhas, @old = null irá anular a senha antiga do sa, @new = ‘123456’ setará a nova senha como 123456 e @loginame = ‘sa’  identifica que as alterações da senha serão para o usuário sa.

Ao clicar em <enter> aparecerá a segunda linha (2>), onde digitaremos go para executar as instruções solicitadas na linha 1>. Ao clicar em <enter> reparaem que retornará para o promprt de comando definido como 1>. É sinal que a instrução foi aceita pelo SQL Server.