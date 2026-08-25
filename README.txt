Candy.flood — Android / GitHub Actions ready

СОСТАВ:
- main.py — последняя версия игры: случайный множитель, 50/50 удача/неудача, ставка сгорает при проигрыше, при выигрыше ставка умножается на выпавший множитель, отдельная анимация раскрытия множителя, ежедневный бонус с возрастающей серией.
- buildozer.spec — готовая конфигурация Buildozer, включая автоматическое принятие Android SDK license.
- .github/workflows/android.yml — GitHub Actions для сборки debug APK без Linux на ПК.

КАК ЗАГРУЗИТЬ:
1. Создай пустой GitHub repository.
2. Загрузи main.py и buildozer.spec в корень репозитория.
3. Создай файл .github/workflows/android.yml и вставь готовый файл из архива, либо загрузи всю папку .github.
4. Открой Actions.
5. Выбери "Android Build".
6. Нажми Run workflow.
7. После успешной сборки открой Artifacts -> Candy-flood-APK.

ВАЖНО:
- Ничего не переименовывай: main.py и buildozer.spec должны лежать в корне.
- Файл workflow должен находиться именно по пути .github/workflows/android.yml.
- Это debug APK для тестирования.
- Для Google Play позже можно добавить отдельный release/AAB workflow.
