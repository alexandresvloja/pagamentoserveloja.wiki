# Trabalhando com Status
Esta classe possui todos os Status em relação a transação.

```java
public class TransacaoEnum {

    public static class QntParcelas {
        public static final int A_VISTA = 1;
        public static final int DUAS_PARCELAS_SEM_JUROS = 2;
        public static final int TRES_PARCELAS_SEM_JUROS = 3;
        public static final int QUATRO_PARCELAS_SEM_JUROS = 4;
        public static final int CINCO_PARCELAS_SEM_JUROS = 5;
        public static final int SEIS_PARCELAS_SEM_JUROS = 6;
        public static final int SETE_PARCELAS_SEM_JUROS = 7;
        public static final int OITO_PARCELAS_SEM_JUROS = 8;
        public static final int NOVE_PARCELAS_SEM_JUROS = 9;
        public static final int DEZ_PARCELAS_SEM_JUROS = 10;
        public static final int ONZE_PARCELAS_SEM_JUROS = 11;
        public static final int DOZE_PARCELAS_SEM_JUROS = 12;
    }

    public static class TipoTransacao {
        public static final int DEBITO = 0;
        public static final int CREDITO = 1;
    }

    public static class StatusSeveloja {
        public static final int CARTAO_EXIGE_INFORMAR_CVV = 1;
        public static final int CARTAO_EXIGE_INFORMAR_SENHA = 2;
        public static final int TRANSAC_SERVELOJA_DEBITO_NAO_PERMITIDO = 3;
        public static final int ENVIANDO_TRANSACAO_SERVELOJA = 4;
        public static final int REGISTRO_TRANSACAO_SERVELOJA_FALHA = 5;
        public static final int REGISTRO_TRANSACAO_SERVELOJA_SUCESSO = 6;
        public static final int REGISTRO_TRANSACAO_SEGURA_SERVELOJA_FALHA = 7;
        public static final int REGISTRO_TRANSACAO_SEGURA_SERVELOJA_SUCESSO = 8;
        public static final int MENSAGEM_ERRO_OBSERVACAO = 9;
    }
    
}
```

## Realizando transação Débito ou Crédito
```java
TransacaoServeloja transacaoServeloja = new TransacaoServeloja();
transacaoServeloja.setTipoTransacao(TransacaoEnum.TipoTransacao.CREDITO);
transacaoServeloja.setTipoTransacao(TransacaoEnum.TipoTransacao.DEBITO);
```

## Informando a quantidade de parcelas
```java
TransacaoServeloja transacaoServeloja = new TransacaoServeloja();
transacaoServeloja.setNumParcelas(TransacaoEnum.QntParcelas.A_VISTA);
transacaoServeloja.setNumParcelas(TransacaoEnum.QntParcelas.DUAS_PARCELAS_SEM_JUROS);
...
transacaoServeloja.setNumParcelas(TransacaoEnum.QntParcelas.DOZE_PARCELAS_SEM_JUROS);
```

## Utilizando os Status da transação
Esses status, são utilizados no Callback _RespostaTransacaoClienteListener_, onde é chamado o método _onRespostaTransacaoCliente(int status, Object o, String s)_.

```java
@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
    switch (status) {
        case TransacaoEnum.StatusSeveloja.CARTAO_EXIGE_INFORMAR_CVV:
            Log.d(TAG, "onRespostaTransacaoCliente: CARTAO_EXIGE_INFORMAR_CVV");
            break;
        case TransacaoEnum.StatusSeveloja.CARTAO_EXIGE_INFORMAR_SENHA:
            Log.d(TAG, "onRespostaTransacaoCliente: CARTAO_EXIGE_INFORMAR_SENHA");
            break;
        case TransacaoEnum.StatusSeveloja.TRANSAC_SERVELOJA_DEBITO_NAO_PERMITIDO:
            Log.d(TAG, "onRespostaTransacaoCliente: TRANSAC_SERVELOJA_DEBITO_NAO_PERMITIDO");
            break;
        case TransacaoEnum.StatusSeveloja.ENVIANDO_TRANSACAO_SERVELOJA:
            Log.d(TAG, "onRespostaTransacaoCliente: ENVIANDO_TRANSACAO_SERVELOJA");
            break;
        case TransacaoEnum.StatusSeveloja.REGISTRO_TRANSACAO_SEGURA_SERVELOJA_FALHA:
            Log.d(TAG, "onRespostaTransacaoCliente: REGISTRO_TRANSACAO_SEGURA_SERVELOJA_FALHA");
            ConteudoResposta conteudoResposta = (ConteudoResposta) o;
            Log.d(TAG, "onRespostaTransacaoCliente: " + conteudoResposta.toString());
            break;
        case TransacaoEnum.StatusSeveloja.REGISTRO_TRANSACAO_SEGURA_SERVELOJA_SUCESSO:
            Log.d(TAG, "onRespostaTransacaoCliente: REGISTRO_TRANSACAO_SEGURA_SERVELOJA_SUCESSO");
            break;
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

## Outros Status
Existem mais alguns possíveis Status, logo, para obter os outros Status, é necessário utilizar a Flag _MENSAGEM_ERRO_OBSERVACAO_ e ler a Observação do Callback, por exemplo: 

```java
@Override
public void onRespostaTransacaoCliente(int status, Object o, String s) {
    Log.d(TAG, "onRespostaTransacaoCliente: Status " + status);
    Log.d(TAG, "onRespostaTransacaoCliente: Obsercação " + s);
    switch (status) {        
        case TransacaoEnum.StatusSeveloja.MENSAGEM_ERRO_OBSERVACAO:
            Log.d(TAG, "onRespostaTransacaoCliente: MENSAGEM_ERRO_OBSERVACAO");
            Log.d(TAG, "onRespostaTransacaoCliente: Obervação" + s);
            break;
        default:
            break;
    }
}
```

## Possíveis observações
* Tabelas desatualizadas
* Operação cancelada pelo usuário
* Transação não aprovada
* Sem conexão com a Internet
* Erro genérico
* Sem conexão com a Pinpad
* Valor inválido para passar a transação
* Cartão removido pelo usuário indevidamente
* Tempo expirado, tente novamente
* Erro na leitura das informações do cartão, tente novamente
* Dispositivo bluetooth não possui a biblioteca compartilhada
* Não houve resposta do Pinpad
* Transação inválida
* Transação rejeitada pelo autorizador
* Cartão de chip inserido pela tarja
* Passar esse cartão usando o CHIP não é suportado, por favor repita a operação usando Tarja Magnética