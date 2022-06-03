# Application Insights

## Startup
> services.AddApplicationInsightsTelemetry();

## Program.cs

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                })
                .ConfigureLogging((context, builder) =>
                {
                    builder.AddApplicationInsights(context.Configuration["APPINSIGHTS_INSTRUMENTATIONKEY"]);

                    builder.AddFilter<ApplicationInsightsLoggerProvider>("", LogLevel.Information);
                });

## Funcs to execute later

                Func<Task<Certificado>> func = async () => await GetCertificado(cnpj);

                var certificado = await func.Invoke();


                Func<string, Task<Certificado>> func = async (cnpjFuncParam) => await GetCertificado(cnpjFuncParam);

                var certificado = await func.Invoke(cnpj);