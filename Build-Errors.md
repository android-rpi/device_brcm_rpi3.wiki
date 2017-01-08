### Jack GC running out of memory
 Add the following line to BoardConfig.mk
  
 ANDROID_JACK_VM_ARGS := -Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4096m