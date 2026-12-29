# SyQon Scripts for PixInsight

PixInsight scripts that run the locally installed SyQon applications: Studio, Parallax, Prism and Starless. The SyQon applications themselves are not included.

The scripts come from [SyQon-Hub/PixInsight_Scripts](https://github.com/SyQon-Hub/PixInsight_Scripts). This repository publishes them as a PixInsight update repository.

**Supporting SyQon Studio 1.2.3: Parallax V2 and Orbit, Prism Quantum, Axiom V4 ScarRepair Lite, RCLH, SpikeGen1 and DeepGradient Pro V1**

![SyQon Studio](images/syqonpanel.png)

## Repository URL

```
https://raw.githubusercontent.com/fixinside/SyQon/main/
```

## Installing from the repository

1. In PixInsight, open **Resources > Updates > Manage Repositories**.
2. Click **Add**, paste the URL above and confirm with **OK**. Close the window with **Done**.
3. Choose **Resources > Updates > Check for Updates**, select the *SyQon Scripts* package and click **Apply**.

   PixInsight then warns that the update repository has no valid signature. This repository isn't signed, so the warning is expected. Click **Yes** to download the package.

   ![Warning: the update repository has no valid signature](images/missingsignature.png)

4. Restart PixInsight if it asks you to.
5. The scripts are now under **Script > SyQon**: Studio, Parallax, Prism and Starless.

From then on, **Check for Updates** gets you new versions automatically.

If you previously added the scripts by hand through *Script > Feature Scripts… > Add*, remove those entries there, so the scripts don't appear twice in the menu.
