Gerencia todas operações em relação a transação com a Pinpad e no Aplicativo.

* Construtor
```java
public ServelojaTransacaoUtils(Activity activity)
```

* Inicializa os serviços da transação. Recebe como parâmetro se deseja efetuar as transações em modo desenvolvimento.
```java
public void iniciarSistemaTransacaoServeloja(boolean modoDesenvolvedor)
```

* Obtém a chave de acesso. É passado como parâmetro o Callback responsável por receber a resposta da aquisição da chave de acesso. Automaticamente os dados são salvos na biblioteca, mas para nível de organização e desenvolvimento, é possível visualizar qual foi a chave de acesso.
```java
public void obterChaveAcesso(RespostaObterChaveAcessoListener respostaObterChaveAcessoListener);

@Override
public void onRespostaObterChaveAcesso(boolean b, ObterChaveAcessoResposta obterChaveAcessoResposta, String s) {
    Log.d(TAG, "onRespostaObterChaveAcesso: Status " + b);
    Log.d(TAG, "onRespostaObterChaveAcesso: ChaveResposta " + obterChaveAcessoResposta.toString());
    Log.d(TAG, "onRespostaObterChaveAcesso: Observação " + s.toString());
}
```

* Através deste método, a biblioteca irá verificar se o aparelho possui as permissões necessárias para utilizar os serviços das transações. É necessário verificar essas permissões, antes de abrir a Activity que irá tratar as transações.
```java
public void checkPermissao()
```

* Permissões necessárias:
```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```
 
* Inicializa a transação, passando como parâmetro um TransacaoServeloja e o Callback que irá receber a resposta da transação.
```java
public void iniciarTransacao(TransacaoServeloja transacaoServeloja, RespostaTransacaoClienteListener respostaTransacaoClienteListener)

@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
}
```