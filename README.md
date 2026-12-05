# github-workflows-gerar.yml
actions/setup-gradle@v4         with:           gradle-version: '8.7'       - run: gradle assembleDebug         working-directory: projeto       - uses: actions/upload-artifact@v4         with:           name: CaosEmPecas-apk           path: projeto/app/build/outputs/apk/debug/app-debug.apk
