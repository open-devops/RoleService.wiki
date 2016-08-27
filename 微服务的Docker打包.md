提到Java App 的打包，很重要的工具就是Maven以及为其开发的一个插件 docker-maven-plugin，使用 docker:build 的 Goal 来进行Docker构建。具体步骤如下

#POM.xml 的相关设定
```xml
<plugin>
    <groupId>com.spotify</groupId>
    <artifactId>docker-maven-plugin</artifactId>
	<configuration>
		<imageName>pipeline-role-service</imageName>
		<forceTags>true</forceTags>
		<imageTags>
			<imageTag>latest</imageTag>
		</imageTags>
		<baseImage>java</baseImage>
		<entryPoint>["java", "-jar", "/${project.build.finalName}.jar"]</entryPoint>
		<resources>
			<resource>
				<targetPath>/</targetPath>
				<directory>${project.build.directory}</directory>
				<include>${project.build.finalName}.jar</include>
			</resource>
		</resources>
	</configuration>
</plugin>
```
#DOKCER_HOST的指定。
POM配置项几乎不需要修改就可以直接运行，默认这个插件会去寻找 _**tcp://localhost:2375**_ 来完成构建的工作，当你的Docker环境在远端服务器上时，你需要在Maven运行环境变量里面设置_**DOCKER_HOST=tcp://serverip:serverport**_ 。例如在Eclipse环境下面（如图：图暂缺）：

#巨大的DOCKER文件的裁剪
另外，默认Java 8 的 Docker Base Image ***Very Huge！！！***, 随便打包都是 700多M，因此我们建议使用 ***alpine*** 的 Java 环境来构建Docker,修改 baseImage为 ***java:alpine***，所有的Java Docker 环境都在下面的链接中，可以根据具体情况来使用。

基于java:alpine打包成的Image仅仅有不到200M。

https://hub.docker.com/_/java/

#容器的自动运行