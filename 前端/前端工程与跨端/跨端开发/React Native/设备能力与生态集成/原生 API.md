在移动端调用硬件，必须要处理用户权限，不申请就直接调用 API，会导致 App 直接崩溃。

## 相机与相册

### 相机 API

目前的 RN 生态中，主要有两个库可以调用相机：

- `expo-camera`：适合大多数常规场景，开箱即用，对开发者非常友好
- `react-native-vision-camera`：支持多线程处理器，适合做复杂的实时图像识别、人脸追踪或者高帧率视频流，但原生环境相对复杂

作为学习和上手，我们直接使用最新的 `expo-camera` 进行学习。

首先在项目中安装一下：

```bash
npx expo install expo-camera
```

然后就可以直接使用了，一般就是引导用户授权，然后在需要展示的地方进行展示：

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";
import { Button, Text, View } from "react-native";

const App = () => {
  // 首先获取权限相关的钩子
  const [permission, requestCameraPermissions] = useCameraPermissions();

  // 正在加载权限 先返回一个空视图
  if (!permission) {
    return (
      <View>
        <Text>请先获取相机权限</Text>
        <Button onPress={requestCameraPermissions} title="授予相机权限" />
      </View>
    );
  }

  // 用户拒绝了权限
  if (!permission.granted) {
    return (
      <View>
        <Text>请授予相机权限后继续</Text>
        <Button onPress={requestCameraPermissions} title="授予相机权限" />
      </View>
    );
  }

  // 权限通过，正常渲染相机画面
  return (
    <View style={{ flex: 1 }}>
      <Text>下面是相机画面</Text>
      <CameraView
        // 设置使用的摄像机是后置还是前置
        facing="back"
        style={{ flex: 1 }}
      />
    </View>
  );
};

export default App;
```

则在手机上可以看到：

![6b0065dcb755250172626bbc4a58c8c4](../../../../../_attachments/6b0065dcb755250172626bbc4a58c8c4-20260305191407-l44bx8j.jpg)

### Linking API

这里存在一个问题，如果用户点击了拒绝，那么再怎么点击请求权限，都不会再有任何申请权限的提示了。

也就是 `requestCameraPermissions` 方法就算调用，也不会有任何反应。

在现在前端生态中，标准的解决思路是：引导用户跳转到系统设置页面，手动开启。

在 RN 中，我们可以直接调用原生提供的 Linking API：

```tsx
import { Linking } from 'react-native';

// 在某个按钮的点击事件中调用：
Linking.openSettings();
```

这样就可以直接呼出系统设置，而不是仅仅在应用内进行提示了。

### 相册 API

在 Web 端，我们通常使用 `<input type="file" />` 来选择图片，但是在 RN 中我们需要调用系统的相册 API。

目前最常用也最稳定的方案是 `expo-image-picker`，还是需要先进行安装：

```tsx
npx expo install expo-image-picker
```

随后就可以实现一个选择图片预览的功能了：

```tsx
import * as ImagePicker from "expo-image-picker";
import { useState } from "react";
import { Button, Image, StyleSheet, View } from "react-native";

export default function App() {
  // 保存选中图片的本地 URI
  const [imageUri, setImageUri] = useState<string | null>(null);

  const pickImage = async () => {
    // 异步调用系统相册
    let result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images, // 限制只能选图片
      allowsEditing: true, // 开启系统自带的裁剪 UI
      aspect: [1, 1], // 强制裁剪成 1:1 方形（适合做头像）
      quality: 0.8, // 压缩图片质量 (0 到 1 之间)，避免图片太大导致内存溢出
    });

    console.log(result); // 实际开发中可以打印出来看看结构

    // 如果用户没有取消选择
    if (!result.canceled) {
      // 提取选中图片的 URI 并存入状态
      setImageUri(result.assets[0].uri);
    }
  };

  return (
    <View style={styles.container}>
      <Button title="打开相册选头像" onPress={pickImage} />

      {/* 只有当 imageUri 存在时，才渲染 Image 组件 */}
      {imageUri && <Image source={{ uri: imageUri }} style={styles.image} />}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
  },
  image: {
    width: 200,
    height: 200,
    marginTop: 20,
    borderRadius: 100, // 变圆形
  },
});
```

浏览器中，就是正常的选择图片；手机端的话，会出现一个允许自由裁剪的样式。

![56bf9ff49da7d7b6c3d84bc6769479c2](../../../../../_attachments/56bf9ff49da7d7b6c3d84bc6769479c2-20260305192408-0r7vvyt.jpg)

这里的原理为：

- `launchImageLibraryAsync`：挂起用户在系统的相册界面选择图片或者取消选择
- `result.canceled`：一定要判断，因为用户可能啥都没选
- `result.assets[0].uri`：选择文件以后的路径，我们可以拿这个路径来渲染图片

> [!tip]
> 可以简单想一想：为什么 RN 中的图片非要弄两种加载方式？
>
> 可以回想一下 Vite 或者 Webpack，RN 的底层使用的是 Metro 打包器，它的原理为：
>
> - `require('./xxx.png')`：Metro 在打包 App 的时候，能够静态分析到这张图片，它会真实的把这个图片放入 App 安装包中，并且分配一个独立的资源 ID 方便访问
> - `source={{ uri: imageUrl }}`：打包器肯定无法预知这个路径，这种属于动态资源；RN 会直接把这个 uri 字符串丢给底层的 iOS 或者 Android 原生图片加载库，让原生系统去网络上下载，或者去手机的文件系统中进行读取。
>
> 正因为这两者的逻辑不同，所以 RN 才进行了一个区分。

## 地理位置与地图集成

移动端中，获取用户的地理位置和展示地图，通常是由不同的库来实现。

1. 获取位置：需要调用手机底层的 GPS/Wi-Fi 定位模块
2. 展示地图：需要将经纬度数据交给地图引擎进行渲染

### 获取地理位置

我们在 RN 中通常通过 `expo-location` 获取地理位置，还是需要先安装：

```bash
npx expo install expo-location
```

和相机是一样的，还是需要先申请权限；移动端的位置权限，通常分为前台使用允许和始终允许，我们大部分情况只需要申请前台使用。

申请权限后，就可以获取当前的经纬度了：

```tsx
import * as Location from "expo-location";
import { useState } from "react";
import { Button, StyleSheet, Text, View } from "react-native";

export default function App() {
  // 记录位置
  const [location, setLocation] = useState<Location.LocationObject>();

  // 获取地址的方法
  const getLocation = async () => {
    // 首先 申请前台的位置权限
    const { status } = await Location.requestForegroundPermissionsAsync();

    // 判断状态
    if (status !== "granted") {
      console.error("授权后可以获取位置信息");
      return;
    }

    // 随后 获取准确位置
    const currentLocation = await Location.getCurrentPositionAsync();
    setLocation(currentLocation);
  };
  return (
    <View style={styles.container}>
      <Text style={styles.text}>当前位置获取如下</Text>
      <Text>维度：{location?.coords.latitude || "-"}</Text>
      <Text>经度：{location?.coords.longitude || "-"}</Text>
      <Text>精准度：{location?.coords.accuracy || "-"} 米</Text>
      <Button title="获取位置" onPress={getLocation} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
  },

  text: {
    fontSize: 20,
  },
});
```

![f8bcc1b28832ab20650e0c2d8760603c](../../../../../_attachments/f8bcc1b28832ab20650e0c2d8760603c-20260305194930-2q28kzc.jpg)

总体来说，这个精准度还是比较准的。

### 集成地图

既然都有坐标了，我们自然需要渲染出来，这里最权威的地图库是 `react-native-maps`，还是先安装一下：

```tsx
npx expo install react-native-maps
```

然后就可以显示地图了，后面使用大概如下：

```tsx
// 概念代码
<MapView
  style={{ flex: 1 }}
  initialRegion={{
    latitude: 39.9042,
    longitude: 116.4074,
    latitudeDelta: 0.0922, // 控制缩放比例
    longitudeDelta: 0.0421,
  }}
>
  {/* 在地图上打个标记点（大头针） */}
  <Marker coordinate={{ latitude: 39.9042, longitude: 116.4074 }} />
</MapView>
```

> 因为真实业务中的地图数据一般都是需要 APIKey 才可以渲染的，目前我们只需要能够获取坐标就行
