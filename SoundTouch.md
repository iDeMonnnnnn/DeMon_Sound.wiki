[SoundTouch源码地址](https://gitlab.com/soundtouch/soundtouch)  
[SoundTouch文档地址](https://www.surina.net/soundtouch/)

### 简介
>[SoundTouch](https://www.surina.net/soundtouch/) is an open-source audio processing library for changing the Tempo, Pitch and Playback Rates of audio streams or audio files. 
>- Tempo (time stretch): Changes the sound to play at faster or slower tempo than originally without affecting the sound pitch.
>- Pitch (key) : Changes the sound pitch or key while keeping the original tempo (speed).
>- Playback Rate : Changes both tempo and pitch together as if a vinyl disc was played at different RPM rate.

### 翻译
>SoundTouch 是一个开源音频处理库，用于更改音频流或音频文件的速度、音高和播放速率。
>- 速度 （时间拉伸）：改变声音以比原来更快或更慢的速度播放而不影响音高。
>- 音高（键）：在保持原始速度（速度）的同时改变音高或键。
>- 播放速率：一起改变速度和音高，就像以不同的 RPM 速率播放黑胶唱片一样。

### 示例
完整示例代码参考:[SoundTouchActivity.kt](https://github.com/iDeMonnnnnn/DeMon_Sound/blob/master/app/src/main/java/com/demon/changevoice/SoundTouchActivity.kt)

|方法|范围|说明|
|--|--|--|
|setPitchSemiTones(float pitch)|[-12,12]|=0为正常不变调；(0,12]清亮；[-12,0)低沉|
|setTempo(float tempo)|>0|=1正常不变速；(0,1)慢速；>1为快速|
|setSpeed(float speed)|>0|=1正常不变速也不变调；(0,1)慢速低沉；>1快速清亮|


```js
   /**
     * 执行变声，耗时，需要在子线程中执行
     *
     * @param path 音频文件路径，WAV格式
     * @param savePath 变声后文件保存路径，输出WAV格式
     */
    private fun process(path: String, savePath: String) {
        try {
            val st = SoundTouch()
            st.setTempo(tempo) //速度
            st.setSpeed(speed) //速度&音调
            st.setPitchSemiTones(pitch) //音调
            val res = st.processFile(path, savePath)
           //res==0 变声成功
           if (res == 0) {
               //播放savePath   
             } else {
               showToast(SoundTouch.getErrorString())
            }
        } catch (e: Exception) {
            e.printStackTrace()

        }
    }
```