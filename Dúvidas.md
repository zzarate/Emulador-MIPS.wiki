## Como executar?
Primeiro você precisa ter o arquivo executável java, para isso na sessão de releases baixe o executável .jar da última versão disponível (pretendemos disponibilizar um script para compilação posteriormente). Insira os binários do código que deseja executar no mesmo diretório do arquivo.

Digite "java -jar" seguido do nome do arquivo (Ex.: Emulador-mips-v0.7-alpha.jar), em seguida o nome do arquivo binário da seção de texto do seu programa e do arquivo da seção de dados, nessa ordem respectivamente. Caso inverta a ordem seu programa não será executado.

Ex. de comando: "`java -jar Emulador-mips-v0.7-alpha.jar arquivo_text.bin arquivo_data.bin`" 

No final da execução do programa, será impresso na tela, os valores dos registradores e de todas as posições na memoria.

## Qual versão do Java eu preciso ter?
Java 11 ou superior. Para consultar sua versão certifique-se de ter instalado o Java em sua máquina e, no terminal, digite "java -version" (sem aspas).


