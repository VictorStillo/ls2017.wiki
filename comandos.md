-> Exibir o conteúdo de um arquivo, via linha de comandos, com as linhas numeradas.  
 cat -n filename.type

-> Apresentar os nomes dos arquivos com a extensão .java, contidos em determinado diretório, em ordem decrescente do número de linhas.  
 find . -type f -name "*.java"

-> Assumindo que todos os arquivos de teste possuem o sufixo Test.java, contar quantos desses arquivos estão presentes em um dado diretório.  
 ls -d *Test.java* | wc -l

-> Listar todos os arquivos com a extensão .java que possuem a sequência de caracteres main.  
 ls -d *main*.java | wc -l

