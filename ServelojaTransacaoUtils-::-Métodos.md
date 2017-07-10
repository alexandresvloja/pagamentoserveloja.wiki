Gerencia todas operações em relação a transação com a Pinpad e no Aplicativo.

* Construtor
```java
public ServelojaTransacaoUtils(Activity activity)
```

* Inicializa os serviços da transação. Recebe como parâmetro se deseja efetuar as transações em modo desenvolvimento, e por padrão, não instala as tabelas da Stone.
```java
public void iniciarSistemaTransacaoServeloja(boolean modoDesenvolvedor)
```
* A biblioteca possui duas tabelas para download, logo, ao permitir que seja baixado automaticamente as tabelas, é necessário que informe qual método deseja utilizar (indiceTabela = 1 | indiceTabela = 2).

```java
public void iniciarSistemaTransacaoServeloja(boolean modoDesenvolvedor, boolean instalarTabelas, int indiceTabela)
```

* Método para download da tabela (indiceTabela = 1)
```java
Log.d(TAG, "downloadTabelas1: ");
activeApplicationProvider.setDialogMessage("Ativando o aplicativo...");
activeApplicationProvider.setDialogTitle("Aguarde");
activeApplicationProvider.setActivity(activity);
activeApplicationProvider.setWorkInBackground(true);
activeApplicationProvider.setConnectionCallback(new StoneCallbackInterface() {
    public void onSuccess() {
        Log.d(TAG, "onSuccess: ");
        if (respostaInstalacaoTabelasStone != null)
            respostaInstalacaoTabelasStone.onRespostaInstalacaoTabelas(true, "Tabelas baixdadas com sucesso");
    }

    public void onError() {
        Log.d(TAG, "onError: ");
        if (respostaInstalacaoTabelasStone != null)
            respostaInstalacaoTabelasStone.onRespostaInstalacaoTabelas(true,
                    "Falha ao efetuar o download das tabelas");
    }
});
activeApplicationProvider.execute();    
```

* Método para download da tabela (indiceTabela = 2)
```java
final DownloadTablesProvider downloadTablesProvider = new DownloadTablesProvider(activity, GlobalInformations.getUserModel(0));
downloadTablesProvider.setDialogMessage("Baixando as tabelas, por favor aguarde");
downloadTablesProvider.setWorkInBackground(false); // para dar feedback ao usuario ou nao.
downloadTablesProvider.setConnectionCallback(new StoneCallbackInterface() {
    public void onSuccess() {
        if (respostaInstalacaoTabelasStone != null)
            respostaInstalacaoTabelasStone.onRespostaInstalacaoTabelas(true, "Tabelas baixdadas com sucesso");
    }

    public void onError() {
        if (respostaInstalacaoTabelasStone != null)
            respostaInstalacaoTabelasStone.onRespostaInstalacaoTabelas(false,
                    "Falha ao efetuar o download das tabelas");
    }
});
downloadTablesProvider.execute();  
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