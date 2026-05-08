cmake_minimum_required(VERSION 3.4.1)  # for example

# Force C++14 to avoid 'register' keyword errors with NDK 27
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library( mecab_dart

    # Sets the library as a shared library.
    SHARED

    # Provides a relative path to your source file(s).
    ../ios/Classes/char_property.cpp 
    ../ios/Classes/eval.cpp
    ../ios/Classes/nbest_generator.cpp
    ../ios/Classes/tokenizer.cpp
    ../ios/Classes/connector.cpp
    ../ios/Classes/iconv_utils.cpp
    ../ios/Classes/param.cpp
    ../ios/Classes/utils.cpp
    ../ios/Classes/context_id.cpp
    ../ios/Classes/libmecab.cpp
    ../ios/Classes/string_buffer.cpp
    ../ios/Classes/viterbi.cpp
    ../ios/Classes/dictionary.cpp
    ../ios/Classes/dart_ffi.cpp
    ../ios/Classes/tagger.cpp
    ../ios/Classes/writer.cpp
)

# Required for Android 15+ 16 KB page-size support.
# AGP 8.5.1+ would set this automatically, but this plugin still pins AGP 7.3.0.
target_link_options(mecab_dart PRIVATE "-Wl,-z,max-page-size=16384")
