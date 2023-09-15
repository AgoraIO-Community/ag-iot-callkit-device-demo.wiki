# 产品概述
声网灵隼物联网平台（下文称声网灵隼）可以为音视频设备提供一站式上云和自主智能化开发提供基于声网的实时音视频的呼叫管理能力。

## 概览
声网灵隼包含以下组件：
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/apaas2.jpg)
### 物联网云服务平台
为设备端和客户端提供云服务。包括产品管理、应用管理、运营中心和激活码管理。

### 设备端SDK
包含呼叫、实时音视频等服务。你需要自行实现账号管理和设备管理相关逻辑。

### 客户端示例项目
包含呼叫、实时音视频等服务。你需要自行实现账号管理和设备管理相关逻辑。

# 快速开始
你需要在[声网控制台](https://console.shengwang.cn/)中开通并配置灵隼物理网服务。

## 创建声网项目
参考以下步骤创建一个声网项目并进入项目详情页面。您也可以使用已创建的声网项目，但鉴权模式必须是 APP ID + Token。
1. 进入[声网控制台](https://console.shengwang.cn/)的项目管理页面。
2. 在项目管理页面，点击创建项目按钮。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/1-1.png)
3. 在弹出的对话框内输入项目名称，选择使用“IOT”的场景/产品，然后选择鉴权模式为安全模式：APP ID + Token（推荐）。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/1-2.png)
4. 点击确认按钮。新建的项目会显示在项目管理页面中。您可以在项目管理页面查看项目基本信息，包括 App ID、项目阶段、项目名称、创建日期。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/1-3.png)
5. 点击配置，可以进入项目详情页面，查看和修改 App 证书、项目状态、拓展能力的启用情况等。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/1-4.png)

## 开通灵隼物联网服务
在项目配置页面，参考以下步骤开通灵隼物联网服务：
1. 选择服务配置栏，找到“灵隼物联网”，点击启用开通灵隼服务。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/2-1.png)
2. 点击启用（您的所有数据将会存储在服务节点）。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/2-2.png)
3. 选择“灵隼2.0“并提交。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/2-3.png)

## 创建灵隼物联网产品
1. 点击产品开发菜单下的产品列表，在右侧找到创建新产品按钮并点击。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/3-1.png)
2. 点击创建新产品，输入产品名称并提交，随后进入产品编辑页面。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/3-2.png)
3. 输入产品的基础信息，完成产品创建环节。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/3-3.png)
4. 在产品列表中会出现您创建的产品。每个产品有一个独有的产品 ID，即 Product Key。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/3-4.png)

## 开发配置
在左边导航栏中点击开发配置，进入配置页面，App ID自动生成。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/4-1.png)
1. 输入步骤1中项目管理页面的App证书。
2. 点击”查看ID和密钥“并下载ID与密钥(请妥善保存文件)。输入下载后的RESTful API 客户的ID和密钥并点击保存。
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/4-2.png)
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/4-3.png)

## 获取激活码(一机一密)
请联系sales@agora.io并提供以下信息：
* 企业CID：声网分配给每个企业(组织)的唯一标识。你可以注册账号并在[声网控制台](https://console.shengwang.cn/)的账号设置页面获取CID。
* 激活码类型：激活码分为测试激活码和正式激活码。声网推荐你在集成测试阶段选用测试激活码，正式上线前改用正式激活码。
* 启用激活码的项目ID(App ID)列表：App ID 为声网分配给每个项目的唯一标识，从属于 CID。

激活码申请通过后，会在灵隼控制下的激活码管理的订单管理页面生成相应订单。点击生成即可生成相应激活码，文件中的一组Node ID、Node Secret为一组激活码，同设备唯一绑定。(**请妥善管理激活码申请信息与相应订单对应关系**)
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/5-1.png)
![](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/images/5-2.png)

## 运行示例程序

* 参考设备端[README](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/README.md)集成并运行设备端。
* 参考移动端([Android](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/README.md)/[IOS](https://github.com/AgoraIO-Community/ag-iot-callkit-device-demo/blob/main/README.md))README集成并运行移动端




