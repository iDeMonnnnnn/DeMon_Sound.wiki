## 基于SoundTouch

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