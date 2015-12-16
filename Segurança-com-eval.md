# Usando eval em código desconhecido de uma forma segura


Sim, o TrPython usa a função `eval` do python para executar os comandos digitados no console. Isso é bem perigoso em um ambiente exposto. Por exemplo, o usuário poderia digitar o seguinte comando:

    __import__("os").system("rm -rf /")

E diga adeus ao seu sistema, mas graças ao [pypy](http://pypy.org/) isso não é um problema.
O Pypy te permite criar um ambiente python em uma sandbox que não permite que código malicioso seja executado:


> 
o Pypy oferece um nível de sandbox similar ao sandbox de sistema operacional( [SECCOMP](https://code.google.com/p/seccompsandbox/wiki/overview) - LINUX), mas implementado de uma forma portável. Para usa-lo um programa python regular e seguro inicia um subprocesso que é uma versão sandbox do pypy. Esse subprocesso pode rodar código python inseguro, mas todo a entrada e saída do programa é serializada para a entrada/saída padrão do sitema sem ser realmente executada.


> Barreiras adicionais são colocadas para limitar a quantidade de RAM e CPU usado.

[Pypy-sandbox-feature](http://doc.pypy.org/en/latest/sandbox.html)

É assim que o TryPython faz/fará em seu ambiente de produção.

_Para mais informações sobre como o pypy-sandbox funciona e como criá-lo acesse a documentação do [pypy](http://doc.pypy.org/en/latest/sandbox.html)._