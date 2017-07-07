Gerencia todas operações em relação a comunicação Bluetooth com a Pidpad

* Construtor
```java
public ServelojaBluetooth(Activity activity)
```

* Define o ouvinte dos Status do Bluetooth. Através deste ouvinte, é possível obter os dispositivos encontrados, os estados (ativado ou desativado) e a finalização de procura de dispositivos.
```java
public void setStatusBluetoothListener(StatusBluetoothListener statusBluetoothListener)
```

* Após chamar esse método, um serviço será inicializado, e assim, detectará todas alterações referente aos Status do Bluetooth, onde essas alterações serão passadas para o ouvinte definido no método setStatusBluetoothListener(). É passado como parâmetro, se deseja que a própria biblioteca, gerencie as permissões para utilizar o Bluetooth do aparelho.
```java
public void iniciarServicoBluetooth(boolean checkPermissoes)
```

* Permissões necessárias

```xml
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```    

* Para o serviço do Bluetooth
```java
public void pararServicoBluetooth()
```

* Verifica se o Bluetooth do aparelho, está ativo.
```java
public boolean checkBluetoothAtivado()
```

* Inicializa a procura por dispositivos.
```java
public boolean iniciarProcuraDispositivos()
```

* Para a procura por dispositivos.
```java
public boolean pararProcuraDispositivo()
```

* Envia uma solicitação para o usuário ativar o Bluetooth do aparelho.
```java
public void solicitarAtivacaoBluetooth()
```

* Na requisição de ativação do Bluetooth, a aplicação pode interceptar e tratar sua resposta, verificando se a requisição foi feita pela constante: 

    * ServelojaBluetooth.SOLICITACAO_HABILITAR_BLUETOOTH
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    Log.d(TAG, "onActivityResult: requestCode " + requestCode);
    // resultCode = -1, indica que o usuário aceitou habilitar o Bluetooth
    if (requestCode == ServelojaBluetooth.SOLICITACAO_HABILITAR_BLUETOOTH && resultCode == -1) {
        Log.d(TAG, "onActivityResult: resultCode " + resultCode);
        ...
    }
}
```

* Obtém uma lista de dispositivos já pareados.
```java
public Set<BluetoothDevice> getDispositivosPareados()
```

* Inicializa a comunicação com a Pinpad passada como parâmetro (BluetoothDevice)
```java
public void iniciarComunicacaoPinpad(final BluetoothDevice dispositivo, final RespostaConexaoBlueetothPinpadListener respostaConexaoBlueetothPinpadListener)
```

* Verifica se existe comunicação entre o aparelho e a Pinpad
```java
public boolean servelojaBluetooth.checkPinpadConectado()
```