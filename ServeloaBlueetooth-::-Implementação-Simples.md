```java
public class BluetoothActivity extends AppCompatActivity implements StatusBluetoothListener {
    
    private ServelojaBluetooth servelojaBluetooth;
    private Button btAbrirDialogProcurarDispositivos;

    @Override
    protected void onCreate(Bundle savedInstanceState) {

        servelojaBluetooth = new ServelojaBluetooth(this);
        servelojaBluetooth.setStatusBluetoothListener(this);
        servelojaBluetooth.iniciarServicoBluetooth(true);

        btAbrirDialogProcurarDispositivos = (Button) findViewById(R.id.ac_main_bt_abrir_dialog);

        btAbrirDialogProcurarDispositivos.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // verifica se o Bluetooth está ativo
                if (servelojaBluetooth.checkBluetoothAtivado()) {
                    // inicia a busca por dispositivos
                    servelojaBluetooth.iniciarProcuraDispositivos();
                } else {
                    // caso o bluetooth não esteja ativo, solicita o usuário que o ative
                    servelojaBluetooth.solicitarAtivacaoBluetooth();
                }
            }
        });

    }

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

    @Override
    public void onDispositivoEncontradoBluetooth(BluetoothDevice bluetoothDevice) {
        Log.d(TAG, "onDispositivoEncontradoBluetooth: " + bluetoothDevice.getName());
        ...
    }

    @Override
    public void onEstadoAlteradoBluetooth(int estadoAtual, int estadoAnterior) {
        Log.d(TAG, "onEstadoAlteradoBluetooth: estadoAtual " + estadoAtual + " ,estadoAnterior " + estadoAnterior);
        ...
    }

    @Override
    public void onProcuraDispositivoFinalizadaBluetooth() {
        Log.d(TAG, "onProcuraDispositivoFinalizadaBluetooth: ");
        ...
    }

}
```

Outra forma de implementar o ouvinte StatusBluetoothListener

```java
servelojaBluetooth.setStatusBluetoothListener(new StatusBluetoothListener() {
    
    @Override
    public void onDispositivoEncontradoBluetooth(BluetoothDevice bluetoothDevice) {
        Log.d(TAG, "onDispositivoEncontradoBluetooth: " + bluetoothDevice.getName());
        ...
    }

    @Override
    public void onEstadoAlteradoBluetooth(int estadoAtual, int estadoAnterior) {
        Log.d(TAG, "onEstadoAlteradoBluetooth: estadoAtual " + estadoAtual + " ,estadoAnterior " + estadoAnterior);
        ...
    }

    @Override
    public void onProcuraDispositivoFinalizadaBluetooth() {
        Log.d(TAG, "onProcuraDispositivoFinalizadaBluetooth: ");
        ...
    }
    
});
```