Para realizar uma transação, basta criar um objeto, ServelojaTransação, um Callback para obter a resposta da transação, e utilizar o método

```java
public void iniciarTransacao(TransacaoServeloja transacaoServeloja, RespostaTransacaoClienteListener respostaTransacaoClienteListener)

@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {

}
```

No Callback, poderá ser retornado vários Status (para consultar os Status [clique aqui](https://github.com/alexandresvloja/pagamentoserveloja/wiki/ServelojaTransacaoUtils-::-Trabalhando-com-Status)), e/ou Objetos e Mensagem de observação. 

Em uma transação realizada pelo cartão Visa ou Mastercard, a resposta da transação irá conter um dos seguintes Status:

```java
public static final int REGISTRO_TRANSACAO_SERVELOJA_SUCESSO = 6;
public static final int REGISTRO_TRANSACAO_SERVELOJA_FALHA = 5;
```
## Exemplo :: Transação Visa ou Mastercard

```java
@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
    switch (status) {  
        case TransacaoEnum.StatusSeveloja.REGISTRO_TRANSACAO_SERVELOJA_FALHA:
            Log.d(TAG, "onRespostaTransacaoCliente: REGISTRO_TRANSACAO_SERVELOJA_FALHA");
            break;
        case TransacaoEnum.StatusSeveloja.REGISTRO_TRANSACAO_SERVELOJA_SUCESSO:
            Log.d(TAG, "onRespostaTransacaoCliente: REGISTRO_TRANSACAO_SERVELOJA_SUCESSO");
            PedidoPinPadResposta pedidoPinPadResposta = (PedidoPinPadResposta) o;
            Log.d(TAG, "onRespostaTransacaoCliente: " + pedidoPinPadResposta.toString());
            break;
        default:
            break;
    }
}
```

### REGISTRO_TRANSACAO_SERVELOJA_SUCESSO
Caso a transação seja efetuada com sucesso, irá retornar um Objeto (PedidoPinPadResposta), e através dele, é possível verificar os dados retornados pela transação.

```java
public class PedidoPinPadResposta {
    public int codRetorno;
    public String idPedido;
    public DsErro[] dsErro;
}

public class DsErro {
    public int codErro;
    public String descErro;
    public String erroConcatenado;
}
```

## Transação de outras bandeiras (SEGURA)
Transações com outras bandeiras, será realizado uma transação segura, e pode retornar outros Status:
```java
public static final int CARTAO_EXIGE_INFORMAR_CVV = 1;
public static final int CARTAO_EXIGE_INFORMAR_SENHA = 2;
public static final int TRANSAC_SERVELOJA_DEBITO_NAO_PERMITIDO = 3;
public static final int REGISTRO_TRANSACAO_SEGURA_SERVELOJA_FALHA = 7;
public static final int REGISTRO_TRANSACAO_SEGURA_SERVELOJA_SUCESSO = 8;
```

### CARTAO_EXIGE_INFORMAR_CVV
Indica que o cartão utilizado exige o código de segurança, logo, é necessário que de alguma forma o usuário informe o CVV para continuar com a transação. Esse código é passado para o método:
```java
String cvv = "123";
servelojaTransacaoUtils.informarCvv(cvv);
```
Por exemplo:
```java
@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
    switch (status) {
        case TransacaoEnum.StatusSeveloja.CARTAO_EXIGE_INFORMAR_CVV:
            Log.d(TAG, "onRespostaTransacaoCliente: CARTAO_EXIGE_INFORMAR_CVV");
            abrirDialogExigeCvv();
            break;
        ...
    }
}

private void abrirDialogExigeCvv() {
    Log.d(TAG, "abrirDialogExigeCvv: ");
    new MaterialDialog.Builder(this)
    .inputRangeRes(3, 3, R.color.red)
    .title("Transação Segura")
    .content("Informe o código de segurança do cartão")
    .inputType(InputType.TYPE_CLASS_TEXT)
    .input("Código de segurança - CVV", "", new MaterialDialog.InputCallback() {
        @Override
        public void onInput(MaterialDialog dialog, CharSequence input) {
            servelojaTransacaoUtils.informarCvv(input.toString());
            dialog.dismiss();
        }
    }).show();
}
```

### CARTAO_EXIGE_INFORMAR_SENHA
Indica que o cartão utilizado exige a senha, logo, é necessário que de alguma forma o usuário informe a Senha para continuar com a transação. A senha é passada para o método:
```java
String senha = "123456";
servelojaTransacaoUtils.informarSenha(senha);
```
Por exemplo:
```java
@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
    switch (status) {
        case TransacaoEnum.StatusSeveloja.CARTAO_EXIGE_INFORMAR_SENHA:
            Log.d(TAG, "onRespostaTransacaoCliente: CARTAO_EXIGE_INFORMAR_SENHA");
            abrirDialogExigeSenha();
            break;
        ...
    }
}

private void abrirDialogExigeCvv() {
    Log.d(TAG, "abrirDialogExigeCvv: ");
    new MaterialDialog.Builder(this)
    .inputRangeRes(3, 3, R.color.red)
    .title("Transação Segura")
    .content("Informe o código de segurança do cartão")
    .inputType(InputType.TYPE_CLASS_TEXT)
    .input("Código de segurança - CVV", "", new MaterialDialog.InputCallback() {
        @Override
        public void onInput(MaterialDialog dialog, CharSequence input) {
            servelojaTransacaoUtils.informarCvv(input.toString());
            dialog.dismiss();
        }
    }).show();
}
```
### REGISTRO_TRANSACAO_SEGURA_SERVELOJA_SUCESSO
Caso a transação seja efetuada com sucesso, irá retornar um Objeto (ConteudoResposta), e através dele, é possível verificar os dados retornados pela transação.

```java
public class PedidoPinPadResposta {
    public int codRetorno;
    public String numeroAutorizacao;
    public String mensagemRetorno;
    public long idTransacao;
}
```