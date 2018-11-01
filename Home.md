## 临时任务 ##
### 1）docker运行jar###
**1.把jar包上传到服务器确定目录下**

**2.第一个编写dockerfile文件**

	简单格式：
	第一行：from 使用哪个镜像
	第二行：作者签名
	第三行：简化 jar 的名字路径 （#：表示注释掉）
	第四行：执行 java -jar 命令 （CMD：在启动容器时才执行此行。RUN：构建镜像时就执行此行）
	第五行：设置对外端口为 8080

	简单示例：
	FROM openjdk:8-jre-alpine
	MAINTAINER dw33qq
	COPY jar/aligenie-0.0.1-SNAPSHOT.jar  /app.jar
	CMD java -jar /app.jar
	EXPOSE 8080

**3.通过dockerfile 文件生成本工程的镜像：docker build -t aligenie .**

此行命令最后有一个点，表示使用当前上下文中的 dockerfile 文件（上图中当前路径下绿色的那个dockerfile） 。
docker images 查看已有镜像  ，docker build -t aligenie .  构建镜像，-t ：给镜像取名为 aligenie 

	[root@instance-2pgbp0tz dockerFiles]# docker build -t aligenie .
	Sending build context to Docker daemon  23.43MB
	Step 1/5 : FROM openjdk:8-jre-alpine
	8-jre-alpine: Pulling from library/openjdk
	4fe2ade4980c: Already exists 
	6fc58a8d4ae4: Pull complete 
	819f4a45746c: Pull complete 
	Digest: sha256:e8a689c4b2913f07e401e5e9325d66cecc33d30738aadf1dbe3db5af70997742
	Status: Downloaded newer image for openjdk:8-jre-alpine
	 ---2e01f547f003
	Step 2/5 : MAINTAINER dw33qq
	 ---Running in 689274923d53
	Removing intermediate container 689274923d53
	 ---466af49b5060
	Step 3/5 : COPY jar/aligenie-0.0.1-SNAPSHOT.jar  /app.jar
	 ---aa084a0c4f1e
	Step 4/5 : CMD java -jar /app.jar
	 ---Running in dd3b5e944c5d
	Removing intermediate container dd3b5e944c5d
	 ---0a3f9db01c4b
	Step 5/5 : EXPOSE 8080
	 ---Running in 65db966741b1
	Removing intermediate container 65db966741b1
	 ---abdce73856b7
	Successfully built abdce73856b7
	Successfully tagged aligenie:latest
	[root@instance-2pgbp0tz dockerFiles]# docker images
	REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
	aligenie            latest              abdce73856b7        18 seconds ago      106MB
	openjdk             8-jre-alpine        2e01f547f003        7 days ago          83MB
	ubuntu              latest              ea4c82dcd15a        13 days ago         85.8MB
	alpine              latest              196d12cf6ab1        7 weeks ago         4.41MB
	hello-world         latest              4ab4c602aa5e        7 weeks ago         1.84kB

**4.通过镜像启动容器 docker run -d -p 80:8080 --name aligenie_container aligenie**

docker run -d -p 80:8080 --name aligenie_container aligenie：
    -d 后台运行、
	最后一个 aligenie 是引用的镜像的名字、
    --name aligenie_container 给容器取名为 aligenie_container （取名参数前面是两短横线）、
    -p 80:8080 端口映射，注意是小写 p （前面一个80是浏览器上访问用的端口，后面一个8080是工程本身设置的端口，两者可不一样）

	[root@instance-2pgbp0tz dockerFiles]# docker run -d -p 80:8080 --name aligenie_container aligenie
	5b3fcaec40e5188ac22c252251bdcb44c249fff80266aed87779e9a61bc7570e
	[root@instance-2pgbp0tz dockerFiles]# docker ps
	CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                  NAMES
	5b3fcaec40e5        aligenie            "/bin/sh -c 'java -j…"   21 seconds ago      Up 20 seconds       0.0.0.0:80->8080/tcp   aligenie_container
	133f4fb044da        ubuntu              "/bin/bash"              21 hours ago        Up 21 hours                                boring_davinci
	[root@instance-2pgbp0tz dockerFiles]# docker logs aligenie_container 
	
	  .   ____          _            __ _ _
	 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
	( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
	 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
	  '  |____| .__|_| |_|_| |_\__, | / / / /
	 =========|_|==============|___/=/_/_/_/
	 :: Spring Boot ::        (v2.0.5.RELEASE)
	
	2018-11-01 06:37:30.237  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : Starting AligenieApplication v0.0.1-SNAPSHOT on 5b3fcaec40e5 with PID 1 (/app.jar started by root in /)
	2018-11-01 06:37:30.247  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : No active profile set, falling back to default profiles: default
	2018-11-01 06:37:30.434  INFO 1 --- [           main] ConfigServletWebServerApplicationContext : Refreshing org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@2eafffde: startup date [Thu Nov 01 06:37:30 GMT 2018]; root of context hierarchy
	2018-11-01 06:37:32.629  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
	2018-11-01 06:37:32.679  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
	2018-11-01 06:37:32.679  INFO 1 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet Engine: Apache Tomcat/8.5.34
	2018-11-01 06:37:32.699  INFO 1 --- [ost-startStop-1] o.a.catalina.core.AprLifecycleListener   : The APR based Apache Tomcat Native library which allows optimal performance in production environments was not found on the java.library.path: [/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64/server:/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64:/usr/lib/jvm/java-1.8-openjdk/jre/../lib/amd64:/usr/java/packages/lib/amd64:/usr/lib64:/lib64:/lib:/usr/lib]
	2018-11-01 06:37:32.807  INFO 1 --- [ost-startStop-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
	2018-11-01 06:37:32.808  INFO 1 --- [ost-startStop-1] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 2405 ms
	2018-11-01 06:37:32.892  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.ServletRegistrationBean  : Servlet dispatcherServlet mapped to [/]
	2018-11-01 06:37:32.899  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'characterEncodingFilter' to: [/*]
	2018-11-01 06:37:32.899  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'hiddenHttpMethodFilter' to: [/*]
	2018-11-01 06:37:32.899  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'httpPutFormContentFilter' to: [/*]
	2018-11-01 06:37:32.899  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'requestContextFilter' to: [/*]
	2018-11-01 06:37:33.846  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/**/favicon.ico] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
	2018-11-01 06:37:34.139  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerAdapter : Looking for @ControllerAdvice: org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@2eafffde: startup date [Thu Nov 01 06:37:30 GMT 2018]; root of context hierarchy
	2018-11-01 06:37:34.268  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/skill/demo],methods=[POST]}" onto public com.alibaba.da.coin.ide.spi.standard.ResultModel<com.alibaba.da.coin.ide.spi.standard.TaskResult> com.dw.aligenie.controller.RequestController.getResponse(java.lang.String,org.springframework.http.HttpHeaders)
	2018-11-01 06:37:34.269  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/test],methods=[GET]}" onto public java.lang.String com.dw.aligenie.controller.RequestController.test()
	2018-11-01 06:37:34.276  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/error],produces=[text/html]}" onto public org.springframework.web.servlet.ModelAndView org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController.errorHtml(javax.servlet.http.HttpServletRequest,javax.servlet.http.HttpServletResponse)
	2018-11-01 06:37:34.276  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/error]}" onto public org.springframework.http.ResponseEntity<java.util.Map<java.lang.String, java.lang.Object>> org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController.error(javax.servlet.http.HttpServletRequest)
	2018-11-01 06:37:34.315  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/webjars/**] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
	2018-11-01 06:37:34.316  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/**] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
	2018-11-01 06:37:34.394  WARN 1 --- [           main] ion$DefaultTemplateResolverConfiguration : Cannot find template location: classpath:/templates/ (please add some templates or check your Thymeleaf configuration)
	2018-11-01 06:37:34.718  INFO 1 --- [           main] o.s.j.e.a.AnnotationMBeanExporter        : Registering beans for JMX exposure on startup
	2018-11-01 06:37:34.766  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
	2018-11-01 06:37:34.772  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : Started AligenieApplication in 5.277 seconds (JVM running for 5.941)
	2018-11-01 06:38:10.809  INFO 1 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring FrameworkServlet 'dispatcherServlet'
	2018-11-01 06:38:10.809  INFO 1 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : FrameworkServlet 'dispatcherServlet': initialization started
	2018-11-01 06:38:10.835  INFO 1 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : FrameworkServlet 'dispatcherServlet': initialization completed in 26 ms       
	[root@instance-2pgbp0tz dockerFiles]# docker port aligenie_container 
	8080/tcp -> 0.0.0.0:80

**5.postman 和浏览器 顺利请求到 aligenie 工程中的接口，说明部署成功**

![](https://i.imgur.com/1PmuNFr.jpg)


### 2）将本地镜像推送（push）到Docker Hub ###

**1. 在本地Linux登录docker**
	
		[root@instance-2pgbp0tz dockerFiles]# docker login
		Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
		Username: dw33qq
		Password: 
		WARNING! Your password will be stored unencrypted in /root/.docker/config.json.
		Configure a credential helper to remove this warning. See
		https://docs.docker.com/engine/reference/commandline/login/#credentials-store
		
		Login Succeeded

**2. tag修改镜像名称**
	
		[root@instance-2pgbp0tz dockerFiles]# docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		aligenie            latest              abdce73856b7        About an hour ago   106MB
		openjdk             8-jre-alpine        2e01f547f003        7 days ago          83MB
		ubuntu              latest              ea4c82dcd15a        13 days ago         85.8MB
		alpine              latest              196d12cf6ab1        7 weeks ago         4.41MB
		hello-world         latest              4ab4c602aa5e        7 weeks ago         1.84kB
		[root@instance-2pgbp0tz dockerFiles]# docker tag aligenie:latest dw33qq/run-jar-example-remote
		[root@instance-2pgbp0tz dockerFiles]# docker images
		REPOSITORY                      TAG                 IMAGE ID            CREATED             SIZE
		dw33qq/run-jar-example-remote   latest              abdce73856b7        About an hour ago   106MB
		aligenie                        latest              abdce73856b7        About an hour ago   106MB
		openjdk                         8-jre-alpine        2e01f547f003        7 days ago          83MB
		ubuntu                          latest              ea4c82dcd15a        13 days ago         85.8MB
		alpine                          latest              196d12cf6ab1        7 weeks ago         4.41MB
		hello-world                     latest              4ab4c602aa5e        7 weeks ago         1.84kB

**3. 推送镜像到Docker Hub**

		[root@instance-2pgbp0tz dockerFiles]# docker push dw33qq/run-jar-example-remote
		The push refers to repository [docker.io/dw33qq/run-jar-example-remote]
		25a22407dc26: Pushed 
		9bca1faaa73e: Mounted from library/openjdk 
		0c3170905795: Mounted from library/openjdk 
		df64d3292fd6: Mounted from library/openjdk 
		latest: digest: sha256:6bbea0dd1caeea0ddda47e7d87fef6bbfee6bcd34694ac8761ef0d97ffd7e4ab size: 1159

**4. 访问Docker Hub发布镜像**

![](https://i.imgur.com/UtCoLBF.jpg)
**5. Docker 使用发布的镜像**

		[root@instance-2pgbp0tz dockerFiles]# docker images
		REPOSITORY                      TAG                 IMAGE ID            CREATED             SIZE
		dw33qq/run-jar-example-remote   latest              abdce73856b7        About an hour ago   106MB
		aligenie                        latest              abdce73856b7        About an hour ago   106MB
		openjdk                         8-jre-alpine        2e01f547f003        7 days ago          83MB
		ubuntu                          latest              ea4c82dcd15a        13 days ago         85.8MB
		alpine                          latest              196d12cf6ab1        7 weeks ago         4.41MB
		hello-world                     latest              4ab4c602aa5e        7 weeks ago         1.84kB
		[root@instance-2pgbp0tz dockerFiles]# docker run -it --name remote-aligenie-container dw33qq/run-jar-example-remote
		
		  .   ____          _            __ _ _
		 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
		( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
		 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
		  '  |____| .__|_| |_|_| |_\__, | / / / /
		 =========|_|==============|___/=/_/_/_/
		 :: Spring Boot ::        (v2.0.5.RELEASE)
		
		2018-11-01 07:56:11.847  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : Starting AligenieApplication v0.0.1-SNAPSHOT on 288d65ae99e8 with PID 1 (/app.jar started by root in /)
		2018-11-01 07:56:11.851  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : No active profile set, falling back to default profiles: default
		2018-11-01 07:56:11.994  INFO 1 --- [           main] ConfigServletWebServerApplicationContext : Refreshing org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@2a3046da: startup date [Thu Nov 01 07:56:11 GMT 2018]; root of context hierarchy
		2018-11-01 07:56:14.496  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
		2018-11-01 07:56:14.534  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
		2018-11-01 07:56:14.535  INFO 1 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet Engine: Apache Tomcat/8.5.34
		2018-11-01 07:56:14.552  INFO 1 --- [ost-startStop-1] o.a.catalina.core.AprLifecycleListener   : The APR based Apache Tomcat Native library which allows optimal performance in production environments was not found on the java.library.path: [/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64/server:/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64:/usr/lib/jvm/java-1.8-openjdk/jre/../lib/amd64:/usr/java/packages/lib/amd64:/usr/lib64:/lib64:/lib:/usr/lib]
		2018-11-01 07:56:14.639  INFO 1 --- [ost-startStop-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
		2018-11-01 07:56:14.639  INFO 1 --- [ost-startStop-1] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 2660 ms
		2018-11-01 07:56:14.728  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.ServletRegistrationBean  : Servlet dispatcherServlet mapped to [/]
		2018-11-01 07:56:14.732  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'characterEncodingFilter' to: [/*]
		2018-11-01 07:56:14.733  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'hiddenHttpMethodFilter' to: [/*]
		2018-11-01 07:56:14.733  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'httpPutFormContentFilter' to: [/*]
		2018-11-01 07:56:14.733  INFO 1 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'requestContextFilter' to: [/*]
		2018-11-01 07:56:15.560  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/**/favicon.ico] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
		2018-11-01 07:56:15.810  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerAdapter : Looking for @ControllerAdvice: org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@2a3046da: startup date [Thu Nov 01 07:56:11 GMT 2018]; root of context hierarchy
		2018-11-01 07:56:15.906  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/skill/demo],methods=[POST]}" onto public com.alibaba.da.coin.ide.spi.standard.ResultModel<com.alibaba.da.coin.ide.spi.standard.TaskResult> com.dw.aligenie.controller.RequestController.getResponse(java.lang.String,org.springframework.http.HttpHeaders)
		2018-11-01 07:56:15.914  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/test],methods=[GET]}" onto public java.lang.String com.dw.aligenie.controller.RequestController.test()
		2018-11-01 07:56:15.918  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/error],produces=[text/html]}" onto public org.springframework.web.servlet.ModelAndView org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController.errorHtml(javax.servlet.http.HttpServletRequest,javax.servlet.http.HttpServletResponse)
		2018-11-01 07:56:15.919  INFO 1 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped "{[/error]}" onto public org.springframework.http.ResponseEntity<java.util.Map<java.lang.String, java.lang.Object>> org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController.error(javax.servlet.http.HttpServletRequest)
		2018-11-01 07:56:15.945  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/webjars/**] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
		2018-11-01 07:56:15.945  INFO 1 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped URL path [/**] onto handler of type [class org.springframework.web.servlet.resource.ResourceHttpRequestHandler]
		2018-11-01 07:56:16.010  WARN 1 --- [           main] ion$DefaultTemplateResolverConfiguration : Cannot find template location: classpath:/templates/ (please add some templates or check your Thymeleaf configuration)
		2018-11-01 07:56:16.254  INFO 1 --- [           main] o.s.j.e.a.AnnotationMBeanExporter        : Registering beans for JMX exposure on startup
		2018-11-01 07:56:16.327  INFO 1 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
		2018-11-01 07:56:16.337  INFO 1 --- [           main] com.dw.aligenie.AligenieApplication      : Started AligenieApplication in 5.235 seconds (JVM running for 5.897)
		
		------------------------------------------------------------------------------------------------------
		
		[root@instance-2pgbp0tz ~]# docker ps
		CONTAINER ID        IMAGE                           COMMAND                  CREATED             STATUS              PORTS                  NAMES
		288d65ae99e8        dw33qq/run-jar-example-remote   "/bin/sh -c 'java -j…"   26 seconds ago      Up 24 seconds       8080/tcp               remote-aligenie-container
		5b3fcaec40e5        aligenie                        "/bin/sh -c 'java -j…"   About an hour ago   Up About an hour    0.0.0.0:80->8080/tcp   aligenie_container
		133f4fb044da        ubuntu                          "/bin/bash"              22 hours ago        Up 22 hours                                boring_davinci
		[root@instance-2pgbp0tz ~]# 

### 3)docker 集群配置 ###