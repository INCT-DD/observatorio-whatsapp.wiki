As micro-ferramentas presentes aqui dependem da obtenção da base de dados descriptografada do WhatsApp. Para obtê-las, tendo certeza que o app está instalado em um aparelho rooteado e que a ferramenta `adb` está instalada no computador (recomendamos a instalação através do Chocolatey), conecte o aparelho celular ao seu PC e extraia as bases de dados usando os seguintes comandos:

`adb pull /storage/emulated/legacy/databases ./` - Para copiar as bases já descriptografadas;

`adb pull /storage/emulated/legacy/key ./` - Para copiar a chave privada do seu usuário, e;

`adb pull /storage/emulated/legacy/WhatsApp/Databases/ ./` - Para copiar as bases de backup ainda criptografadas.