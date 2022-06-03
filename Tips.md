#Application Insights

##Startup
> services.AddApplicationInsightsTelemetry();

##Program.cs

`        public static IHostBuilder CreateHostBuilder(string[] args) =>`
            `Host.CreateDefaultBuilder(args)`
                `.ConfigureWebHostDefaults(webBuilder =>`
                `{`
                    `webBuilder.UseStartup<Startup>();`
                `})`
                `.ConfigureLogging((context, builder) =>`
                `{`
                    `builder.AddApplicationInsights(context.Configuration["APPINSIGHTS_INSTRUMENTATIONKEY"]);`

                    `builder.AddFilter<ApplicationInsightsLoggerProvider>("", LogLevel.Information);`
                `});`