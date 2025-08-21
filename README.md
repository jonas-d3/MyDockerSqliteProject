jonas.holbech@apply.agency
veryshh1234

mkdir MyDockerSqliteProject
cd MyDockerSqliteProject
dotnet new umbraco -n MyDockerSqliteProject
docker build -t umbraco-sqlite .

add dev container conf files (cli + node)