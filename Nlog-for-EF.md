# NLOG配置
>     <?xml version="1.0" encoding="utf-8" ?>
>     <nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
>     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
>		  <variable name="logDirectory" value="logs/${shortdate}"/>  
>		  <targets>
>			<target name="con" xsi:type="Console"  layout="${longdate} | ${level} | ${callsite} | ${message} ${exception}"/>
>			<target name="file" xsi:type="AsyncWrapper" queueLimit="5000" overflowAction="Discard">
>			  <target xsi:type="File" fileName="${logDirectory}/zj.${logger}.${shortdate}.log"
>					  layout="${longdate} | ${level} | ${callsite} | ${message}  ${exception:format=Message, Type, ShortType, ToString, Method, StackTrace}"
>					  maxArchiveFiles="100" />
>			  </target>    
>		  </targets>
>		  <rules>
>			<logger name="ConsoleApplication1.*" minlevel="Trace" writeTo="con" />
>			<logger name="*" minlevel="Trace" writeTo="file" />
>			<logger name="Microsoft.*" minlevel="Trace" writeTo="blackhole" final="true" />
>		  </rules> 
>     </nlog>


# NLogCommandInterceptor.cs

>     public class NLogCommandInterceptor : IDbCommandInterceptor
>     {
>
>        private static readonly Logger Logger = LogManager.GetCurrentClassLogger();
>
>        public void NonQueryExecuting(
>            DbCommand command, DbCommandInterceptionContext<int> interceptionContext)
>        {
>            LogIfNonAsync(command, interceptionContext);
>        }
>
>        public void NonQueryExecuted(
>            DbCommand command, DbCommandInterceptionContext<int> interceptionContext)
>        {
>            LogIfError(command, interceptionContext);
>        }
>
>        public void ReaderExecuting(
>            DbCommand command, DbCommandInterceptionContext<DbDataReader> interceptionContext)
>        {
>            LogIfNonAsync(command, interceptionContext);
>        }
>
>        public void ReaderExecuted(
>            DbCommand command, DbCommandInterceptionContext<DbDataReader> interceptionContext)
>        {
>            LogIfError(command, interceptionContext);
>        }
>
>        public void ScalarExecuting(
>            DbCommand command, DbCommandInterceptionContext<object> interceptionContext)
>        {
>            LogIfNonAsync(command, interceptionContext);
>        }
>
>        public void ScalarExecuted(
>            DbCommand command, DbCommandInterceptionContext<object> interceptionContext)
>        {
>            LogIfError(command, interceptionContext);
>        }
>
>        private void LogIfNonAsync<TResult>(
>            DbCommand command, DbCommandInterceptionContext<TResult> interceptionContext)
>        {
>            if (!interceptionContext.IsAsync)
>            {
>                Logger.Warn("Non-async command used: \r\n  {0}", command.CommandText);
>            }
>            else
>            {
>                Logger.Info("async command used: \r\n {0}", command.CommandText);
>            }
>        }
>
>        private void LogIfError<TResult>(
>            DbCommand command, DbCommandInterceptionContext<TResult> interceptionContext)
>        {
>            if (interceptionContext.Exception != null)
>            {
>                Logger.Error(
>                    interceptionContext.Exception,
>                    string.Format("Command failed.\r\n {0} ",
>                        command.CommandText));
>            }
>        }
>     }


# EntityDbContext
>   	 public EntityDbContext()
>            : base("name=test2")
>   	 {
>   	 	//使用NLog打印
>   	 	DbInterception.Add(new NLogCommandInterceptor());
>        }