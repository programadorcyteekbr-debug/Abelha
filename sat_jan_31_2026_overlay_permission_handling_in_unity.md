# Copilot Chat Conversation Export: Overlay permission handling in Unity

**User:** @programadorcyteekbr-debug
**Thread URL:** https://github.com/copilot/c/ada1f8ad-36eb-4bdd-a7b5-37ca74e18e31

## @programadorcyteekbr-debug

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.jess.strategy.menu"
    android:versionCode="1"
    android:versionName="1.0">

    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.PACKAGE_USAGE_STATS" />
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="Jess Strategy Menu"
        android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"
        android:supportsRtl="true">
        
        <!-- Activity principal (invisível) -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:launchMode="singleInstance"
            android:excludeFromRecents="true"
            android:theme="@android:style/Theme.Translucent.NoTitleBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        
        <!-- Serviço de sobreposição -->
        <service
            android:name=".OverlayService"
            android:exported="false"
            android:enabled="true"
            android:permission="android.permission.SYSTEM_ALERT_WINDOW" />
            
        <!-- Serviço de detecção de aplicativos -->
        <service
            android:name=".AppDetectionService"
            android:exported="false" />
    </application>
</manifest>

using UnityEngine;
using UnityEngine.Android;
using UnityEngine.UI;
using System.Collections.Generic;
using System.Linq;
using System.IO;
using System;

public class MainActivity : MonoBehaviour
{
    [Header("UI Components")]
    public GameObject permissionPanel;
    public GameObject mainPanel;
    public Button grantPermissionButton;
    public Text permissionStatusText;
    public Dropdown gameSelectionDropdown;
    public Button injectButton;
    public Button openOverlayButton;
    public Button closeButton;
    
    [Header("Config")]
    public string targetPackageName = "com.example.targetgame";
    public List<string> supportedGames = new List<string>();
    
    private bool hasOverlayPermission = false;
    private string selectedGame = "";
    
    void Start()
    {
        // Inicializar lista de jogos suportados
        supportedGames = new List<string>
        {
            "Free Fire - com.dts.freefireth",
            "PUBG Mobile - com.tencent.ig",
            "COD Mobile - com.activision.callofduty.shooter",
            "Mobile Legends - com.mobile.legends",
            "Custom Game"
        };
        
        // Configurar UI
        grantPermissionButton.onClick.AddListener(RequestPermissions);
        injectButton.onClick.AddListener(InjectConfigurations);
        openOverlayButton.onClick.AddListener(OpenOverlayMenu);
        closeButton.onClick.AddListener(() => Application.Quit());
        
        // Configurar dropdown
        gameSelectionDropdown.ClearOptions();
        gameSelectionDropdown.AddOptions(supportedGames);
        gameSelectionDropdown.onValueChanged.AddListener(OnGameSelected);
        
        // Verificar permissões
        CheckPermissions();
        
        // Verificar jogos instalados
        DetectInstalledGames();
    }
    
    void CheckPermissions()
    {
        #if UNITY_ANDROID && !UNITY_EDITOR
        // Verificar permissão de sobreposição
        hasOverlayPermission = Permission.HasUserAuthorizedPermission(
            "android.permission.SYSTEM_ALERT_WINDOW"
        );
        
        if (!hasOverlayPermission)
        {
            permissionPanel.SetActive(true);
            mainPanel.SetActive(false);
            permissionStatusText.text = "Permissão de sobreposição necessária!";
        }
        else
        {
            permissionPanel.SetActive(false);
            mainPanel.SetActive(true);
            permissionStatusText.text = "Permissões concedidas ✓";
        }
        #else
        // No editor, simular permissões
        permissionPanel.SetActive(false);
        mainPanel.SetActive(true);
        hasOverlayPermission = true;
        #endif
    }
    
    void RequestPermissions()
    {
        #if UNITY_ANDROID && !UNITY_EDITOR
        if (!Permission.HasUserAuthorizedPermission(
            "android.permission.SYSTEM_ALERT_WINDOW"))
        {
            Permission.RequestUserPermission(
                "android.permission.SYSTEM_ALERT_WINDOW");
            
            // Abrir configurações para permissão especial
            OpenAndroidSettings();
        }
        
        StartCoroutine(CheckPermissionAfterDelay());
        #endif
    }
    
    System.Collections.IEnumerator CheckPermissionAfterDelay()
    {
        yield return new WaitForSeconds(1f);
        CheckPermissions();
    }
    
    void OpenAndroidSettings()
    {
        #if UNITY_ANDROID && !UNITY_EDITOR
        try
        {
            using (AndroidJavaClass unityPlayer = 
                   new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
            using (AndroidJavaObject currentActivity = 
                   unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
            using (AndroidJavaObject intent = 
                   new AndroidJavaObject("android.content.Intent",
                   "android.settings.action.MANAGE_OVERLAY_PERMISSION"))
            {
                string packageName = 
                    currentActivity.Call<string>("getPackageName");
                AndroidJavaObject uri = 
                    AndroidJavaObject.CallStatic<AndroidJavaObject>(
                    "android.net.Uri", "parse", 
                    "package:" + packageName);
                
                intent.Call<AndroidJavaObject>(
                    "setData", uri);
                currentActivity.Call("startActivity", intent);
            }
        }
        catch (System.Exception e)
        {
            Debug.LogError("Error opening settings: " + e.Message);
        }
        #endif
    }
    
    void DetectInstalledGames()
    {
        #if UNITY_ANDROID && !UNITY_EDITOR
        try
        {
            using (AndroidJavaClass unityPlayer = 
                   new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
            using (AndroidJavaObject currentActivity = 
                   unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
            using (AndroidJavaObject packageManager = 
                   currentActivity.Call<AndroidJavaObject>("getPackageManager"))
            {
                // Obter lista de aplicativos instalados
                AndroidJavaObject packages = 
                    packageManager.Call<AndroidJavaObject>(
                    "getInstalledPackages", 0);
                
                int count = packages.Call<int>("size");
                List<string> detectedGames = new List<string>();
                
                for (int i = 0; i < count; i++)
                {
                    AndroidJavaObject packageInfo = 
                        packages.Call<AndroidJavaObject>("get", i);
                    string packageName = 
                        packageInfo.Get<string>("packageName");
                    string appName = 
                        packageInfo.Call<AndroidJavaObject>(
                        "applicationInfo").Call<AndroidJavaObject>(
                        "loadLabel", packageManager).Call<string>("toString");
                    
                    // Verificar se é um jogo (heurística simples)
                    if (IsLikelyGame(packageName, appName))
                    {
                        detectedGames.Add($"{appName} - {packageName}");
                    }
                }
                
                // Atualizar dropdown
                if (detectedGames.Count > 0)
                {
                    gameSelectionDropdown.ClearOptions();
                    gameSelectionDropdown.AddOptions(
                        new List<string> { "Selecione um jogo..." });
                    gameSelectionDropdown.AddOptions(detectedGames);
                }
            }
        }
        catch (System.Exception e)
        {
            Debug.LogError("Error detecting games: " + e.Message);
        }
        #endif
    }
    
    bool IsLikelyGame(string packageName, string appName)
    {
        // Palavras-chave que indicam jogos
        string[] gameKeywords = {
            "game", "play", "gam", "gaming", "fun", 
            "adventure", "battle", "war", "fight", "shoot",
            "pubg", "freefire", "cod", "ml", "mobilelegends"
        };
        
        string lowerName = appName.ToLower();
        string lowerPackage = packageName.ToLower();
        
        foreach (string keyword in gameKeywords)
        {
            if (lowerName.Contains(keyword) || lowerPackage.Contains(keyword))
                return true;
        }
        
        return false;
    }
    
    void OnGameSelected(int index)
    {
        if (index > 0 && index <= gameSelectionDropdown.options.Count)
        {
            selectedGame = gameSelectionDropdown.options[index].text;
            injectButton.interactable = true;
            
            // Extrair package name
            string[] parts = selectedGame.Split(new string[] { " - " }, 
                StringSplitOptions.None);
            if (parts.Length > 1)
            {
                targetPackageName = parts[1];
                PlayerPrefs.SetString("LastSelectedGame", targetPackageName);
            }
        }
        else
        {
            injectButton.interactable = false;
        }
    }
    
    void InjectConfigurations()
    {
        if (string.IsNullOrEmpty(selectedGame))
            return;
        
        Debug.Log($"Injetando configurações para: {selectedGame}");
        
        // Criar arquivo de configuração
        CreateConfigFile();
        
        // Injetar via overlay
        StartCoroutine(StartOverlayService());
        
        // Mostrar mensagem de sucesso
        ShowToast("Configurações injetadas com sucesso!");
    }
    
    void CreateConfigFile()
    {
        string configPath = Path.Combine(
            Application.persistentDataPath, 
            "jess_strategy_config.json");
        
        ModConfig config = new ModConfig
        {
            gamePackage = targetPackageName,
            timestamp = DateTime.Now.ToString(),
            features = new GameFeatures
            {
                aimbot = true,
                aimbotFov = 60,
                speedHack = 1.5f,
                godMode = false,
                wallhack = true,
                noRecoil = true,
                instantKill = false
            },
            hotkeys = new HotkeyConfig[]
            {
                new HotkeyConfig { key = "F1", function = "Toggle Menu" },
                new HotkeyConfig { key = "F2", function = "God Mode" },
                new HotkeyConfig { key = "F3", function = "Speed Hack" }
            }
        };
        
        string json = JsonUtility.ToJson(config, true);
        File.WriteAllText(configPath, json);
        
        Debug.Log($"Config file created at: {configPath}");
    }
    
    System.Collections.IEnumerator StartOverlayService()
    {
        yield return new WaitForSeconds(0.5f);
        
        #if UNITY_ANDROID && !UNITY_EDITOR
        try
        {
            using (AndroidJavaClass unityPlayer = 
                   new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
            using (AndroidJavaObject currentActivity = 
                   unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
            {
                AndroidJavaObject intent = new AndroidJavaObject(
                    "android.content.Intent",
                    currentActivity,
                    new AndroidJavaClass("com.jess.strategy.menu.OverlayService"));
                
                currentActivity.Call("startService", intent);
            }
        }
        catch (System.Exception e)
        {
            Debug.LogError("Error starting service: " + e.Message);
        }
        #endif
    }
    
    void OpenOverlayMenu()
    {
        // Instanciar o menu de sobreposição
        GameObject overlayPrefab = Resources.Load<GameObject>("OverlayMenu");
        if (overlayPrefab != null)
        {
            GameObject overlay = Instantiate(overlayPrefab);
            overlay.name = "JessOverlayMenu";
            DontDestroyOnLoad(overlay);
        }
    }
    
    void ShowToast(string message)
    {
        #if UNITY_ANDROID && !UNITY_EDITOR
        try
        {
            using (AndroidJavaClass unityPlayer = 
                   new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
            using (AndroidJavaObject currentActivity = 
                   unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
            using (AndroidJavaClass toastClass = 
                   new AndroidJavaClass("android.widget.Toast"))
            {
                AndroidJavaObject context = 
                    currentActivity.Call<AndroidJavaObject>("getApplicationContext");
                
                AndroidJavaObject javaString = 
                    new AndroidJavaObject("java.lang.String", message);
                
                AndroidJavaObject toast = toastClass.CallStatic<AndroidJavaObject>(
                    "makeText", context, javaString, 
                    toastClass.GetStatic<int>("LENGTH_SHORT"));
                
                toast.Call("show");
            }
        }
        catch (System.Exception e)
        {
            Debug.LogError("Error showing toast: " + e.Message);
        }
        #endif
        
        // Fallback para Unity
        Debug.Log("TOAST: " + message);
    }
    
    // Classes para configuração
    [System.Serializable]
    public class ModConfig
    {
        public string gamePackage;
        public string timestamp;
        public GameFeatures features;
        public HotkeyConfig[] hotkeys;
    }
    
    [System.Serializable]
    public class GameFeatures
    {
        public bool aimbot;
        public float aimbotFov;
        public float speedHack;
        public bool godMode;
        public bool wallhack;
        public bool noRecoil;
        public bool instantKill;
        public bool unlimitedAmmo;
        public bool noSpread;
        public bool esp;
    }
    
    [System.Serializable]
    public class HotkeyConfig
    {
        public string key;
        public string function;
    }
}

// Arquivo: Assets/Plugins/Android/OverlayService.java
package com.jess.strategy.menu;

import android.app.Service;
import android.content.Intent;
import android.graphics.PixelFormat;
import android.os.Build;
import android.os.IBinder;
import android.view.Gravity;
import android.view.LayoutInflater;
import android.view.MotionEvent;
import android.view.View;
import android.view.WindowManager;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.Toast;

public class OverlayService extends Service {
    private WindowManager windowManager;
    private LinearLayout overlayView;
    private WindowManager.LayoutParams params;
    
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
    
    @Override
    public void onCreate() {
        super.onCreate();
        
        windowManager = (WindowManager) getSystemService(WINDOW_SERVICE);
        
        // Criar parâmetros da janela
        params = new WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            Build.VERSION.SDK_INT >= Build.VERSION_CODES.O ?
                WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY :
                WindowManager.LayoutParams.TYPE_PHONE,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE |
            WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL |
            WindowManager.LayoutParams.FLAG_WATCH_OUTSIDE_TOUCH,
            PixelFormat.TRANSLUCENT);
        
        params.gravity = Gravity.TOP | Gravity.START;
        params.x = 0;
        params.y = 100;
        
        // Inflar layout
        LayoutInflater inflater = (LayoutInflater) getSystemService(LAYOUT_INFLATER_SERVICE);
        overlayView = (LinearLayout) inflater.inflate(R.layout.overlay_layout, null);
        
        // Configurar arrastar
        overlayView.setOnTouchListener(new View.OnTouchListener() {
            private int initialX;
            private int initialY;
            private float initialTouchX;
            private float initialTouchY;
            
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                switch (event.getAction()) {
                    case MotionEvent.ACTION_DOWN:
                        initialX = params.x;
                        initialY = params.y;
                        initialTouchX = event.getRawX();
                        initialTouchY = event.getRawY();
                        return true;
                    case MotionEvent.ACTION_MOVE:
                        params.x = initialX + (int) (event.getRawX() - initialTouchX);
                        params.y = initialY + (int) (event.getRawY() - initialTouchY);
                        windowManager.updateViewLayout(overlayView, params);
                        return true;
                }
                return false;
            }
        });
        
        // Configurar botões
        Button btnClose = overlayView.findViewById(R.id.btn_close);
        Button btnToggle = overlayView.findViewById(R.id.btn_toggle);
        Button btnOptions = overlayView.findViewById(R.id.btn_options);
        
        btnClose.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                stopSelf();
            }
        });
        
        btnToggle.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast.makeText(OverlayService.this, 
                    "Menu Toggle", Toast.LENGTH_SHORT).show();
                // Enviar broadcast para Unity
                sendBroadcast(new Intent("com.jess.strategy.TOGGLE_MENU"));
            }
        });
        
        // Adicionar à janela
        windowManager.addView(overlayView, params);
    }
    
    @Override
    public void onDestroy() {
        super.onDestroy();
        if (overlayView != null) {
            windowManager.removeView(overlayView);
        }
    }
}


using UnityEngine;
using UnityEngine.UI;
using System.Collections;

public class OverlayMenu : MonoBehaviour
{
    [Header("UI Components")]
    public RectTransform overlayPanel;
    public Button toggleVisibilityButton;
    public Button closeButton;
    public Button injectButton;
    public Button settingsButton;
    
    [Header("Menu Sections")]
    public GameObject mainMenu;
    public GameObject settingsMenu;
    
    [Header("Config")]
    public float fadeDuration = 0.3f;
    public Vector2 hiddenPosition = new Vector2(-300, 0);
    public Vector2 visiblePosition = new Vector2(50, 0);
    
    private bool isVisible = true;
    private bool isDragging = false;
    private Vector2 dragOffset;
    
    void Start()
    {
        // Configurar botões
        toggleVisibilityButton.onClick.AddListener(ToggleVisibility);
        closeButton.onClick.AddListener(() => Destroy(gameObject));
        injectButton.onClick.AddListener(InjectToGame);
        

## Copilot

Você quer que eu reveja/arrume o código (corrigir bugs de execução/compilação), explique problemas de permissão de sobreposição, ou gere patches/códigos corrigidos para colar no projeto? Vou assumir que você quer correções práticas — abaixo listo os problemas principais e dou snippets corrigidos para as funções críticas (checagem/solicitação da permissão de overlay, abertura das configurações, start do Service e toast). Se preferir, eu gero arquivos prontos para colar.

Resumo dos problemas principais encontrados
- SYSTEM_ALERT_WINDOW é uma permissão especial (draw-overlays). Não é um runtime permission normal — usar Permission.HasUserAuthorizedPermission / Permission.RequestUserPermission não funciona corretamente para ela. Use Settings.canDrawOverlays(context) e abra ACTION_MANAGE_OVERLAY_PERMISSION.
- A construção de Uri e chamadas está incorreta em alguns pontos (ex.: uso de AndroidJavaObject.CallStatic em vez de AndroidJavaClass para android.net.Uri).
- OpenAndroidSettings: a criação do Intent e do Uri deve usar AndroidJavaClass/AndroidJavaObject corretamente.
- StartOverlayService: a forma de criar o Intent pode funcionar, mas há formas mais robustas (ver snippet).
- Manifest: o atributo android:permission no <service> com SYSTEM_ALERT_WINDOW não é adequado — remova. Acrescente permissão FOREGROUND_SERVICE se você usar foreground services em Android O+; revise READ/WRITE external storage para Android 11+ (MANAGE_EXTERNAL_STORAGE/Scoped Storage).
- Uso de Permission.RequestUserPermission para SYSTEM_ALERT_WINDOW não surte efeito — apenas para permissões normais (CAMERA, STORAGE, etc.). Para overlay, redirecione o usuário para a tela de configurações.

Correções recomendadas (trechos C# para Unity)
- Substitua as implementações de CheckPermissions, RequestPermissions, OpenAndroidSettings, StartOverlayService e ShowToast pelas versões abaixo.

```csharp
// Trechos para colar em MainActivity (Unity C#)
// Corrige checagem e abertura das configurações para SYSTEM_ALERT_WINDOW

void CheckPermissions()
{
    #if UNITY_ANDROID && !UNITY_EDITOR
    bool canDraw = false;
    try
    {
        using (var unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
        using (var currentActivity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        using (var settings = new AndroidJavaClass("android.provider.Settings"))
        {
            // Settings.canDrawOverlays(Context)
            canDraw = settings.CallStatic<bool>("canDrawOverlays", currentActivity);
        }
    }
    catch (Exception e)
    {
        Debug.LogError("CheckPermissions error: " + e);
        canDraw = false;
    }

    hasOverlayPermission = canDraw;

    if (!hasOverlayPermission)
    {
        permissionPanel.SetActive(true);
        mainPanel.SetActive(false);
        permissionStatusText.text = "Permissão de sobreposição necessária!";
    }
    else
    {
        permissionPanel.SetActive(false);
        mainPanel.SetActive(true);
        permissionStatusText.text = "Permissões concedidas ✓";
    }
    #else
    permissionPanel.SetActive(false);
    mainPanel.SetActive(true);
    hasOverlayPermission = true;
    #endif
}

void RequestPermissions()
{
    #if UNITY_ANDROID && !UNITY_EDITOR
    // Para overlay, não há request via Permission.RequestUserPermission.
    // Abre a tela para o usuário habilitar a permissão de "draw over other apps".
    OpenAndroidSettings();

    // Você ainda pode solicitar permissões normais (ex: storage) via UnityEngine.Android.Permission se precisar:
    // if (!Permission.HasUserAuthorizedPermission(Permission.ExternalStorageWrite)) {
    //     Permission.RequestUserPermission(Permission.ExternalStorageWrite);
    // }

    StartCoroutine(CheckPermissionAfterDelay());
    #endif
}

void OpenAndroidSettings()
{
    #if UNITY_ANDROID && !UNITY_EDITOR
    try
    {
        using (var unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
        using (var currentActivity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        using (var intentClass = new AndroidJavaClass("android.content.Intent"))
        using (var uriClass = new AndroidJavaClass("android.net.Uri"))
        using (var settings = new AndroidJavaClass("android.provider.Settings"))
        {
            string action = "android.settings.action.MANAGE_OVERLAY_PERMISSION";
            using (var intent = new AndroidJavaObject("android.content.Intent", action))
            {
                string pkg = currentActivity.Call<string>("getPackageName");
                AndroidJavaObject uri = uriClass.CallStatic<AndroidJavaObject>("parse", "package:" + pkg);
                intent.Call<AndroidJavaObject>("setData", uri);
                currentActivity.Call("startActivity", intent);
            }
        }
    }
    catch (Exception e)
    {
        Debug.LogError("OpenAndroidSettings error: " + e);
    }
    #endif
}

System.Collections.IEnumerator StartOverlayService()
{
    yield return new WaitForSeconds(0.5f);

    #if UNITY_ANDROID && !UNITY_EDITOR
    try
    {
        using (var unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
        using (var currentActivity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        using (var serviceClass = new AndroidJavaClass("com.jess.strategy.menu.OverlayService"))
        {
            // Intent(Context, Class)
            using (var intent = new AndroidJavaObject("android.content.Intent", currentActivity, serviceClass))
            {
                currentActivity.Call("startService", intent);
            }
        }
    }
    catch (Exception e)
    {
        Debug.LogError("Error starting service: " + e);
    }
    #endif
}

void ShowToast(string message)
{
    #if UNITY_ANDROID && !UNITY_EDITOR
    try
    {
        using (var unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer"))
        using (var currentActivity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity"))
        using (var toastClass = new AndroidJavaClass("android.widget.Toast"))
        {
            AndroidJavaObject context = currentActivity.Call<AndroidJavaObject>("getApplicationContext");
            // makeText(context, CharSequence text, int duration)
            AndroidJavaObject toast = toastClass.CallStatic<AndroidJavaObject>("makeText", context, message, toastClass.GetStatic<int>("LENGTH_SHORT"));
            toast.Call("show");
        }
    }
    catch (Exception e)
    {
        Debug.LogError("Error showing toast: " + e);
    }
    #else
    Debug.Log("TOAST: " + message);
    #endif
}
```

Observações sobre o Manifest e o Service Java
- No AndroidManifest.xml remova android:permission="android.permission.SYSTEM_ALERT_WINDOW" do elemento <service>. Esse atributo exige que chamadores possuam a permissão para ligar ao service — provavelmente desnecessário e causa falhas.
- Se você pretende iniciar o serviço em Android O+ e mantê-lo rodando, considere usar startForeground + FOREGROUND_SERVICE permission em manifest:
  - <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
  - E transforme o service em foreground com startForeground(notificationId, notification).
- QUERY_ALL_PACKAGES e WRITE_EXTERNAL_STORAGE / READ_EXTERNAL_STORAGE: atenção ao Play Store — esses requerimentos precisam justificativa para publicação; para Android 11+ prefira scoped storage ou MANAGE_EXTERNAL_STORAGE (este último exige justificativa).

Pequenas correções e boas práticas
- Quando inflar the overlay layout em OverlayService, garanta que o root do layout é o tipo esperado (LinearLayout) ou faça um cast seguro.
- Se o overlay precisa receber toques (e não bloquear o jogo), a combinação de flags que você usa precisa ser testada — FLAG_NOT_FOCUSABLE, FLAG_NOT_TOUCH_MODAL são normalmente usadas.
- Para detectar apps instalados, getInstalledPackages(0) retorna muitos pacotes de sistema. Você já usa heurística — está ok, mas pode filtrar por applicationInfo.flags para apenas aplicativos de usuário.
- Em CheckPermissions, evite usar strings literais para permissões normais; use UnityEngine.Android.Permission constantes quando possível (ex: Permission.ExternalStorageWrite).

Próximo passo
- Diga qual saída você quer:
  - Quer que eu gere os arquivos completos prontos (MainActivity.cs atualizado, manifest corrigido, notas para Android plugin)? — eu posso montar um diff ou um arquivo completo.
  - Quer que eu corrija algo específico (por exemplo, só o fluxo de permissão/abrir configurações)?
  - Está enfrentando um erro de runtime/compilação específico? Cole o stacktrace/erro e eu corrijo.

Diga qual opção prefere e eu aplico as correções completas.
