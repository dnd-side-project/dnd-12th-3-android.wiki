# Architecture
적용 아키텍처 - Clean Architecture + MVVM <br> <br>
![스크린샷 2025-01-21 오전 9 11 39](https://github.com/user-attachments/assets/6e98f20f-25a3-4bd1-b146-cdf4550092e0)
<br>

# Stack
- Kotlin 2.0 (K2 Compiler)
- 네트워크: Retrofit2 + OkHttpClient3 (Interceptor, Caching)
- DI: Hilt
- UI: Jetpack Compose
- 직렬화: Kotlin Serialization
- 비동기 처리: Coroutines + Flow
- 에러 핸들링: [sandwich](https://github.com/skydoves/sandwich)
- 유저 어트리뷰션: Firebase
- 지도: Google Maps
- 로컬 데이터 저장: Room, DataStore
- 이미지 로딩: [landscapist](https://github.com/skydoves/landscapist)
- 에러 추적: Google Play Console
- 알림: FCM