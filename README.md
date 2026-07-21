# 5分钟开发一个导航应用

## 1. [加载地图](https://developer.fengmap.com/fmAPI/?url=BaseMap%2Fbasics)

### [楼层组件](https://developer.fengmap.com/fmAPI/?url=Control%2Ffloor)

### [指北针](https://developer.fengmap.com/fmAPI/?url=Control%2Fcompass)

## 2. 定位接入

### Geolocation

```
navigator.geolocation.watchPosition(
	(suc) => {
		const { longitude: x, latitude: y, speed, accuracy } = suc.coords;
		const coord = lonLat2WebMercator({ x, y });
		let current: Coordinate = {type: "GPS",level: this.level,speed,accuracy,...coord};
	},
	(error) => {
		console.log('gps error------', e.code);
	},
	{
		timeout: 10000,//设备位置获取操作的超时时间
		maximumAge: 0,//设定位置缓存时间
		enableHighAccuracy: true,// 是否使用高精度设备
	}
    );
```

## 3.  坐标转换

```
/**
 * wgs84坐标转Web墨卡托
 * @param GPS 经纬度 wgs84坐标系
 * @returns 地图坐标 web墨卡托坐标
 */
export function lonLat2WebMercator(GPS) {
  	let { x: longitude, y: latitude } = GPS;
  	const R = 6378137; // 地球半径，单位：米
	// 将GPS坐标（经纬度）转换为地理坐标（弧度）
  	latitude = latitude * Math.PI / 180;
  	longitude = longitude * Math.PI / 180;
	// 将地理坐标（弧度）转换为Web墨卡托坐标（x, y）
  	const x = R * longitude;
  	const y = R * Math.log(Math.tan((Math.PI / 4) + (latitude / 2)));
 	return { x, y };
}
```

## 4.  获取手机方向

```
window.addEventListener("deviceorientationabsolute",deviceorientationabsolute);
private deviceorientationabsolute = (event: any) => {
    	const angle = event.webkitCompassHeading? event.webkitCompassHeading: 360 - event.alpha;  
	this.updateAngle(-angle);
}
```

## 5. [添加定位点Marker](https://developer.fengmap.com/fmAPI/?url=Marker%2FFMLocationMarker)

## 6. 地图拾取

### [搜索目的地](https://developer.fengmap.com/fmAPI/?url=Search%2FmoreSearch)

### [FMSearchRequest](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMSearchRequest.html)

### [click事件](https://developer.fengmap.com/fmAPI/?url=EventHandle%2FmapClick)

## 7. 路径规划

### [人行导航相关的功能类 FMNavigationWalk](https://developer.fengmap.com/fmAPI/?url=RouteNavi%2Fsidewalk)

### [设置起点 setStartPoint](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#setStartPoint)

### [设置终点 setDestPoint](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#setDestPoint)

### [路径规划 route](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#route)

## 8. 展示路径规划结果

### [路径规划结果 naviResult](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#naviResult)

### [画路径线 drawNaviLine](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#drawNaviLine)

## 9. 开始导航

### [真实导航](https://developer.fengmap.com/fmAPI/?url=Navigation%2FpersonRealNavi)

### [locate](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#locate)

## 10. 导航过程中更新导航信息

### [walking 事件监听](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationWalk.html#event:walking)

### 语音播报导航信息

## 11. 结束导航

### [complete 事件监听](https://developer.fengmap.com/docs/js/v3.2.0/fengmap.FMNavigationDrive.html#event:complete)

# 落地应用还有哪些要干的事

- 路径约束

- 重新规划

- 定位接入

## 特殊场景的问题如何解决定位问题

- 楼层不对

- 空旷区域

- GPS切换

