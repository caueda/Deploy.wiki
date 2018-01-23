# Checkout de artefatos - GIT
Este programa tem por objetivo facilitar o checkout de determinados artefatos (arquivos) de um commit para um branch determinado.
Quando o desenvolvedor finalizar um _ticket_, ele deverá indicar todos os artefatos criados/alterados.

git show --name-only 8537af374023acdd19ed950117d99e53fa6ccb49

* src/pacote/PessoaAction.java
* src/pacote/Pessoa.java
* pages/Pessoa.xhtml

Quando este ticket for testado e aprovado, estes artefatos deverão ser promovidos para o branch de homologação.
Desta forma iremos promover apenas os artefatos listados e não todo o branch. Nos casos em que o chamado se encerrar
com apenas um commit poderá se utilizar o **cherrypick**. Contudo, o processo de teste as vezes envolve diversos commits até que a funcionalidade esteja completamente testada, o que impede a utilização de um único **cherrypick**, sendo mais fácil pegar os artefatos na versão homologada.

***
Ao importar no Eclipse:
<p>Comando para gerar o jar executável:</p>
goals:clean compile assembly:single
