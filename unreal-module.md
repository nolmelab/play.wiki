play 언리얼 모듈은 pulse_fb를 unreal에서 동작하도록 하여 
언리얼로 MORPG / MMORPG 클라이언트 개발을 할 수 있도록 합니다. 

vcpkg와 cmake를 사용하고 있는데 언리얼은 별도의 msbuild 기반의 
빌드 시스템을 갖추고 있어 외부 소스를 포함하도록 해야 합니다. 

boost의 asio, spdlog와 fmt가 외부 의존 라이브러리입니다. 
pulse_fb가 의존하는 기능은 base / net이 전부입니다. 

베타의 데모 앱을 언리얼로 개발합니다. 