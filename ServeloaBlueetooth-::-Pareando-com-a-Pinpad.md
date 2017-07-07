Após procurar os dispositivos é necessário selecionar algum BluetoothDevice para iniciar a comunicação com a Pinpad.

É necessário passar como parâmetro o dispositivo que deseja se comunicar, e o ouvinte para obter a resposta da comunicação, e assim, identificar se a comunicação foi efetuada com sucesso.

```java
public void iniciarComunicacaoPinpad(final BluetoothDevice dispositivo, final RespostaConexaoBlueetothPinpadListener respostaConexaoBlueetothPinpadListener);

@Override
public void onRespostaConexaoBlueetothPinpad(boolean status, List<ErrorsEnum> listaErros, String mensagem) {
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: status " + status);
    // o atributo mensagem, é utilizado para receber alguma observação da comunicação
    Log.d(TAG, "onRespostaConexaoBlueetothPinpad: mensagem " + mensagem);
    // TRUE, caso a comunicação tenha sido estabelecida
    if (status) {
        // confirmação da comunicação Bluetooth
        if (servelojaBluetooth.checkPinpadConectado())
            Toast.makeText(this, "Conexao efetuada com sucesso!", Toast.LENGTH_SHORT).show();
    } else {
        ...
    }
}