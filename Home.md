# CICD Demonstration
## Introduction
A CI/CD pipeline introduces monitoring and automation to improve the process of application development, particularly at the integration and testing phases, as well as during delivery and deployment. Although it is possible to manually execute each of the steps of a CI/CD pipeline, the true value of CI/CD pipelines is realized through automation.

## git flow
### rules
- Do not work on master branch
- Commit to dev branch, push to github and create Pull Request. Code is reviewed in pull request before merged into master
- 
# Semantic Versioning
Semantic versioning (also referred as SemVer) is a versioning system that has been on the rise over the last few years. It has always been a problem for software developers, release managers and consumers. Having a universal way of versioning the software development projects is the best way to track what is going on with the software as new plugins, addons, libraries and extensions are being built almost everyday.
Semantic Versioning is a 3-component number in the format of X.Y.Z, where :

- X stands for a major version.
- Y stands for a minor version.
- Z stands for a patch.
So, SemVer is of the form Major.Minor.Patch.

[Semantic Versioning](https://www.geeksforgeeks.org/introduction-semantic-versioning/)
## Our Pipeline
> # Plan
> > # Trello
> > We use Agile methodology for project management. Sprint planning meetings Monday mornings and sprint reflection meetings Friday Afternoon. Average time for a sprint is 2-3 weeks. Denny is the scrum Master, Mayrick is head of project Theseus and Shaun is head of Project Thornet, and Niven overall project manager.
> # Build
> > # Visual Studio
> > Text editor used for AcquireCore
> > # Visual Studio Code
> > Text editor used for Thornet
> > #  sonarlint
> > Sonarlint analys our C# code as its written. Sonarlint will point out bad logic, security vulnerabilities and other bad coding practice as we develop the system. This ensures our code is of high standard and contribute to consistency, integrity, security and much more.
> > # GitHub
> # Unit Testing
> > # X-Unit
> > # 
> # Code Analysis
> > # sonarqube
> > 
 
> # Release
> > # Docker
> > # Github Actions
> > # Github Packages
> # Deploy
> > # Docker
> > # Docker-compose
> > # nginx
> # Integration Test
> > # Postman
> # Monitoring And Logging 
> > # Grafana




## Docker
```
#Start Build Phase
FROM mcr.microsoft.com/dotnet/core/sdk:3.1-alpine AS build
WORKDIR /SolutionFolder
COPY . .

#Publish performs restore and build
RUN dotnet publish ./AcquireCore.sln -c release -o ./PublishFolder
#copy api controller xml into publish folder
COPY /AcquireCore/Resources/AcquireCore.xml ./PublishFolder
#copy model xml into publish folder
COPY /AcquireModelEntity/Resources/AcquireModelEntity.xml ./PublishFolder
#copy appsettings.json. File variables are not used, dotnet needs file in the folder to function
COPY /AcquireCore/appsettings.json ./PublishFolder
#End Build Phase

#Start Running Phase
FROM mcr.microsoft.com/dotnet/core/aspnet:3.1-alpine AS final
WORKDIR /AcquireCore
EXPOSE 80

COPY --from=build /SolutionFolder/PublishFolder .

#Allow image to talk to SQL Database
RUN apk add --no-cache icu-libs
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

ENTRYPOINT ["dotnet", "AcquireCore.dll"]
#End Running Phase
```


## Docker-Compose & nginx
```
networks:
  acquirenetwork:

version: '3.2'
services:

  proxy:
    container_name: proxy
    depends_on:
    - thonet
    image: nginx:latest
    networks:
    - acquirenetwork
    expose:
    - 80
    ports:
    - "80:80"
    volumes:
    - ./Resources/nginx.conf:/etc/nginx/nginx.conf

  thonet:
    container_name: thonet
    depends_on:
    - acquirecore
    image: docker.pkg.github.com/xpertekacquire/projectthonet/thonet:main
    networks:
    - acquirenetwork
    expose:
    - 3000
    ports:
    - "33000:3000"
    environment:
    - URL
    - PORT
    volumes:
    - ThonetLogs:/var/log

  acquirecore:
    container_name: acquirecore
    depends_on:
    - acquiredatabase
    image: docker.pkg.github.com/xpertekacquire/acquirecore/acquirecore:latest
    networks:
    - acquirenetwork
    expose:
    - 80
    ports:
    - "32000:80"
    environment:
    - ASPNETCORE_ENVIRONMENT
    - DatabaseServer
    - DatabaseName
    - DatabaseUser
    - DatabaseUserPassword
    - ASPNETCORE_URLS
    volumes:
    - AcquireApiLogs:/var/log

  acquiredatabase:
    container_name: acquiredatabase
    image: mcr.microsoft.com/mssql/server:2017-latest-ubuntu
    networks:
    - acquirenetwork
    expose:
    - 1433
    ports:
    - "32500:1433"
    environment:
    - ACCEPT_EULA=Y
    - SA_PASSWORD=${DatabaseUserPassword}
    - MSSQL_PID=Developer
    volumes:
     - Database:/var/opt/mssql/data
     - DatabaseLogs:/var/opt/mssql/log
     - DatabaseSecrets:/var/opt/mssql/secrets

volumes:
 Database:
 DatabaseLogs:
 DatabaseSecrets:
 AcquireApiLogs:
 ThonetLogs:
```




## Github Actions
### AcquireCore BackEnd
```
name: builddockerimage_pushpackages_postmanrun
on:
  push:
    branches: [ master ]

env:
  IMAGE_NAME: acquirecore
  GITHUB_ACCOUNT: XpertekAcquire
  COMPOSE_FILE: DockerCompose/docker-compose.yml
  COMPOSE_RESOURCE_FILE: DockerCompose/Resources/ComposeEV.list
  PROJECT_NAME: acquireenv

  SONARCLOUD_PROJECTKEY: XpertekAcquire_AcquireCore
  SONARCLOUD_ORGANISATIONKEY: sonicboomoooh846-7
  SONARCLOUD_HOSTURL: https://sonarcloud.io
  SONARCLOUD_APIKEY: 24fa4256b3cc8475cb96012c11c1c55dfcd9b115
  SONARCLOUD_BRANCH: master #Currently always master as jobs run on push to master

jobs:

 sonarcloud:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - run: dotnet tool install --global dotnet-sonarscanner
    - run: |
        dotnet sonarscanner begin \
            -k:${{env.SONARCLOUD_PROJECTKEY}} \
            -o:${{env.SONARCLOUD_ORGANISATIONKEY}} \
            -d:sonar.host.url=${{env.SONARCLOUD_HOSTURL}} \
            -d:sonar.login=${{env.SONARCLOUD_APIKEY}} \
            -d:sonar.branch.name=${{env.SONARCLOUD_BRANCH}} \
            -d:sonar.sourceEncoding=UTF-8 \
            -d:sonar.exclusions="**/DockerCompose/**" \
            -d:sonar.coverage.exclusions="**/Startup.cs,**/Program.cs"
    - run: dotnet build ./AcquireCore.sln
    - run: dotnet sonarscanner end /d:sonar.login=${{env.SONARCLOUD_APIKEY}}

 build_publish_modelsentities_package:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: |
            dotnet pack \
                "./AcquireModelEntity/AcquireModelEntity.csproj" \
                -c Release \
                -o "./AcquireModelEntity/Package" \
                -p:PackageVersion="$(date "+%m.%d.%H%M%S")" \
                -p:RepositoryUrl="https://github.com/${{github.repository}}"
      - run: |
            dotnet nuget push \
            "./AcquireModelEntity/Package/$(ls ./AcquireModelEntity/Package/)" \
            --api-key ${{secrets.PAT}} \
            -s "https://nuget.pkg.github.com/${{env.GITHUB_ACCOUNT}}/index.json"

 build_publish_loanfinanceengine_package:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: |
            dotnet pack \
                "./LoanFinanceEngine/LoanFinanceEngine.csproj" \
                -c Release \
                -o "./LoanFinanceEngine/Package" \
                -p:PackageVersion="$(date "+%m.%d.%H%M%S")" \
                -p:RepositoryUrl="https://github.com/${{github.repository}}"
      - run: |
            dotnet nuget push \
            "./LoanFinanceEngine/Package/$(ls ./LoanFinanceEngine/Package/)" \
            --api-key ${{secrets.PAT}} \
            -s "https://nuget.pkg.github.com/${{env.GITHUB_ACCOUNT}}/index.json"

 build_docker_image_push_packages:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: docker build -t $IMAGE_NAME .
      - run: docker login docker.pkg.github.com -u $GITHUB_ACCOUNT -p ${{secrets.PAT}}
      
      - run: |
          IMAGE_ID=docker.pkg.github.com/${{github.repository}}/$IMAGE_NAME

          # Change all uppercase to lowercase
          IMAGE_ID=$(echo $IMAGE_ID | tr '[A-Z]' '[a-z]')

          # Strip git ref prefix from version
          VERSION=$(echo "${{ github.ref }}" | sed -e 's,.*/\(.*\),\1,')

          # Strip "v" prefix from tag name
          [[ "${{ github.ref }}" == "refs/tags/"* ]] && VERSION=$(echo $VERSION | sed -e 's/^v//')

          # Use Docker `latest` tag convention
          [ "$VERSION" == "master" ] && VERSION=latest

          docker tag $IMAGE_NAME $IMAGE_ID:$VERSION
          docker push $IMAGE_ID:$VERSION

 composeenv_postmanrun:
    runs-on: ubuntu-latest
    needs: build_docker_image_push_packages
    steps: 
    - uses: actions/checkout@v2
    - run: echo "${{secrets.PAT}}" | docker login docker.pkg.github.com -u $GITHUB_ACCOUNT --password-stdin
    - run: docker-compose -f $COMPOSE_FILE --env-file $COMPOSE_RESOURCE_FILE --project-name $PROJECT_NAME up -d --remove-orphans
    - run: sleep 30
    - run: docker ps
    
    - name: Install Node
      uses: actions/setup-node@v1
      with: 
        node-version: '16.x'

    - name: Install newman
      run: |
       npm install -g newman
       npm install -g newman-reporter-htmlextra

    - name: Make Directory for results
      run: mkdir -p Postman/Results

    - name: Run POSTMAN collection
      run: |
       newman run Postman/AcquireCore.postman_collection.json -e Postman/Development.postman_environment.json -r htmlextra --reporter-htmlextra-export Postman/Results/AcquireCorePostmanReport.html --reporter-htmlextra-darkTheme  > Postman/Results/AcquireCorePostmanReportDark.html

    - name: Output the run Details
      uses: actions/upload-artifact@v2
      with: 
       name: RunReports
       path: Postman/Results
```
### AcquireCore FrontEnd
```
name: builddockerimage_pushpackages_postmanrun
on:
  push:
    branches: [ main ]

env:
  IMAGE_NAME: thonet
  GITHUB_ACCOUNT: XpertekAcquire

jobs:
 build_docker_image_push_packages:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: docker build -t $IMAGE_NAME .
      - run: docker login docker.pkg.github.com -u $GITHUB_ACCOUNT -p ${{secrets.PAT}}
      
      - run: |
          IMAGE_ID=docker.pkg.github.com/${{github.repository}}/$IMAGE_NAME

          # Change all uppercase to lowercase
          IMAGE_ID=$(echo $IMAGE_ID | tr '[A-Z]' '[a-z]')

          # Strip git ref prefix from version
          VERSION=$(echo "${{ github.ref }}" | sed -e 's,.*/\(.*\),\1,')

          # Strip "v" prefix from tag name
          [[ "${{ github.ref }}" == "refs/tags/"* ]] && VERSION=$(echo $VERSION | sed -e 's/^v//')

          # Use Docker `latest` tag convention
          [ "$VERSION" == "master" ] && VERSION=latest

          docker tag $IMAGE_NAME $IMAGE_ID:$VERSION
          docker push $IMAGE_ID:$VERSION
```
## Github Packages
## SonarQube