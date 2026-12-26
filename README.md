name: AnvilLauncher debug APK
on:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          repository: ZalithLauncher/ZalithLauncher2
          ref: be191e5d7c318ce0d8bb99ece44e6d91d7dadd79
          submodules: recursive
      - name: Ubah menjadi AnvilLauncher
        run: |
          python3 - <<'PY'
          import re,glob,os,base64
          def rd(p): return open(p).read()
          def wr(p,s): open(p,'w').write(s)
          Z='ZalithLauncher/src/main/';J=Z+'java/com/movtery/zalithlauncher/';U=J+'ui/'
          p='ZalithLauncher/gradle.properties';s=rd(p)
          for k,v in dict(launcher_name='AnvilLauncher',launcher_app_name='AnvilLauncher',launcher_short_name='Anvil').items():
              s=re.sub(rf'(?m)^{k}=[^\r\n]*',f'{k}={v}',s)
          wr(p,s)
          # crimson
          p=U+'theme/Color.kt';s=rd(p)
          for n,c in dict(primaryLight='B3102F',primaryContainerLight='FFD9DC',onPrimaryContainerLight='40000A',primaryDark='FFB2B8',onPrimaryDark='67001A',primaryContainerDark='C8102E').items():
              s,k=re.subn(rf'(val {n} = ColorTheme\(Color\(0xFF)\w{{6}}',rf'\g<1>{c}',s);assert k==1,n
          wr(p,s)
          # liquid glass cards + press bounce
          p=U+'components/BackgroundCard.kt';s=rd(p)
          assert s.count('border: BorderStroke? = null,')>=2
          s=s.replace('border: BorderStroke? = null,','border: BorderStroke? = anvilGlassBorder(),')
          s=s.replace('shape: Shape = CardDefaults.shape,','shape: Shape = androidx.compose.foundation.shape.RoundedCornerShape(28.dp),')
          i=s.index('    onClick: () -> Unit,');j=s.index('        onClick = onClick,',i)
          s=s[:j]+'        interactionSource = anvilSource,\n'+s[j:]
          k=s.index('    Card(\n',i)
          s=s[:k]+'''    val anvilSource = androidx.compose.runtime.remember { androidx.compose.foundation.interaction.MutableInteractionSource() }
              val anvilPressed = anvilSource.interactions.anvilIsPressed()
              val anvilScale = androidx.compose.animation.core.animateFloatAsState(
                  targetValue = if (anvilPressed) 0.95f else 1f,
                  animationSpec = androidx.compose.animation.core.spring(dampingRatio = 0.45f),
                  label = "anvilPress"
              ).value
          '''+s[k:]
          a=s.index('        modifier = modifier,',k)
          s=s[:a]+'        modifier = modifier.graphicsLayer(scaleX = anvilScale, scaleY = anvilScale),'+s[a+len('        modifier = modifier,'):]
          s=s.replace('\nimport ','\nimport androidx.compose.ui.graphics.graphicsLayer\nimport ',1)
          s+='''
          @Composable
          private fun anvilGlassBorder(): BorderStroke = BorderStroke(
              1.dp,
              androidx.compose.ui.graphics.Brush.linearGradient(
                  listOf(Color.White.copy(alpha = 0.55f), Color.White.copy(alpha = 0.05f), Color.White.copy(alpha = 0.25f))
              )
          )

          @Composable
          private fun androidx.compose.foundation.interaction.InteractionSource.anvilIsPressed(): Boolean {
              val state = androidx.compose.runtime.produceState(false, this) {
                  interactions.collect {
                      value = it is androidx.compose.foundation.interaction.PressInteraction.Press
                  }
              }
              return state.value
          }
          '''.replace('','')
          s=s.replace('anvilSource.interactions.anvilIsPressed()','anvilSource.anvilIsPressed()')
          if not re.search(r'import androidx\.compose\.ui\.graphics\.Color\n',s): s=s.replace('\nimport ','\nimport androidx.compose.ui.graphics.Color\nimport ',1)
          wr(p,s)
          # about: keep only the required credit and library licences
          p=U+'screens/content/settings/AboutInfoScreen.kt';s=rd(p)
          a=s.index('            animatedItem {');b=s.rfind('animatedItem {',0,s.index('about_library_title'));b=s.rfind('\n',0,b)+1
          s=s[:a]+'''            animatedItem { ctx ->
                          androidx.compose.material3.Text(
                              modifier = Modifier.animated(ctx),
                              text = "AnvilLauncher\\nBased on Zalith Launcher 2, Copyright (C) 2025-2026 MovTery and contributors. GPL-3.0."
                          )
                      }

          '''+s[b:]
          wr(p,s)
          p=J+'setting/LauncherSettings.kt';s=rd(p)
          assert 'ActionMenuSide.END)' in s
          wr(p,s.replace('ActionMenuSide.END)','ActionMenuSide.START)'))
          # visible strings
          for f in glob.glob(Z+'res/values*/strings.xml'):
              L=rd(f).split('\n')
              wr(f,'\n'.join(l if ('Copyright' in l or 'http' in l) else re.sub(r'(?<=[>\s])Zalith ?Launcher( 2)?','AnvilLauncher',l) for l in L))
          # icon
          for f in glob.glob(Z+'res/drawable*/ic_launcher_foreground.*'): os.remove(f)
          os.makedirs(Z+'res/drawable-nodpi',exist_ok=True)
          open(Z+'res/drawable-nodpi/ic_launcher_foreground.webp','wb').write(base64.b64decode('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'))
          # new home layout: content on top, glass dock at the bottom
          p=U+'screens/content/LauncherScreen.kt';s=rd(p)
          s=s.replace('        startGuideOnce(GuideKeys.Main)\n','')
          i=s.index('        val isRtl = LocalLayoutDirection.current');k=s.index('@Composable\nprivate fun ContentMenu(')
          body='''        val dockVersion by VersionsManager.currentVersion.collectAsStateWithLifecycle()
                  val openAccounts: () -> Unit = {
                      backStackViewModel.mainScreen.navigateTo(
                          screenKey = NestedNavKey.AccountManager(FirstLoginMenu.NONE),
                          useClassEquality = true
                      )
                  }
                  val openVersions: () -> Unit = {
                      backStackViewModel.mainScreen.removeAndNavigateTo(
                          remove = NestedNavKey.VersionSettings::class,
                          screenKey = NormalNavKey.VersionsManager
                      )
                  }
                  androidx.compose.foundation.layout.Column(modifier = Modifier.fillMaxSize()) {
                      CompositionLocalProvider(
                          LocalUriHandler provides object : UriHandler {
                              override fun openUri(uri: String) {
                                  onOpenLink(uri)
                              }
                          }
                      ) {
                          ContentMenu(
                              modifier = Modifier.fillMaxWidth().weight(1f),
                              isVisible = isVisible,
                              onLaunchGame = { version -> onLaunchGame(version) },
                              onQuickPlayServer = onQuickPlayServer,
                              onOpenVersionSettings = navigateToVersions
                          )
                      }
                      androidx.compose.foundation.layout.Row(
                          modifier = Modifier.fillMaxWidth().padding(12.dp).height(68.dp),
                          horizontalArrangement = Arrangement.spacedBy(10.dp)
                      ) {
                          BackgroundCard(
                              modifier = Modifier.weight(1.2f).fillMaxHeight(),
                              onClick = openAccounts
                          ) {
                              AccountAvatarRow(
                                  modifier = Modifier.fillMaxWidth(),
                                  avatarSize = 38.dp,
                                  placeholderSize = 34.dp,
                                  textSpacer = 0.dp,
                              )
                          }
                          BackgroundCard(
                              modifier = Modifier.weight(1.4f).fillMaxHeight(),
                              onClick = openVersions
                          ) {
                              androidx.compose.material3.Text(
                                  modifier = Modifier.padding(20.dp),
                                  text = dockVersion?.getVersionName() ?: "Pilih versi",
                                  maxLines = 1
                              )
                          }
                          androidx.compose.material3.Button(
                              modifier = Modifier.weight(1f).fillMaxHeight(),
                              onClick = { onLaunchGame(dockVersion) }
                          ) {
                              androidx.compose.material3.Text(text = "PLAY", style = MaterialTheme.typography.titleLarge)
                          }
                      }
                  }
              }
          }

          '''
          s=s[:i]+body+s[k:]
          for n in ['height','fillMaxHeight','fillMaxWidth','padding','fillMaxSize']:
              if f'import androidx.compose.foundation.layout.{n}\n' not in s: s=s.replace('\nimport ',f'\nimport androidx.compose.foundation.layout.{n}\nimport ',1)
          wr(p,s)
          PY
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "21"
      - uses: gradle/actions/setup-gradle@v5
      - name: Setup NDK
        run: |
          ndk=$(ls -d "$ANDROID_HOME"/ndk/* 2>/dev/null | sort -V | tail -1)
          if [ ! -f "$ndk/source.properties" ]; then
            sdkmanager --install "ndk;27.0.12077973"
            ndk=$(ls -d "$ANDROID_HOME"/ndk/* | sort -V | tail -1)
          fi
          echo "ANDROID_NDK_HOME=$ndk" >> "$GITHUB_ENV"
      - name: Build arm64
        env:
          OAUTH_CLIENT_ID: ${{ secrets.OAUTH_CLIENT_ID }}
          CURSEFORGE_API_KEY: ${{ secrets.CURSEFORGE_API_KEY }}
        run: |
          chmod +x gradlew
          ./gradlew ZalithLauncher:assembleDebug -Darch=arm64
      - uses: actions/upload-artifact@v7
        with:
          name: AnvilLauncher-arm64-debug
          path: ZalithLauncher/build/outputs/apk/debug/*.apk
          if-no-files-found: error
