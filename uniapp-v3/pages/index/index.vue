<template>
	<view class="layout">
		<view class="box1">
		</view>
		<view class="box2"></view>
		<navigator url="/pages/demo1/demo1?name=张三&age=18">跳转到demo1</navigator>
	</view>
</template>

<script setup>
	import { onLoad } from '@dcloudio/uni-app'
	
	onLoad((options) => {
		console.log("options", options);
	})
</script>

<style lang="scss">
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.logo {
		height: 200rpx;
		width: 200rpx;
		margin-top: 200rpx;
		margin-left: auto;
		margin-right: auto;
		margin-bottom: 50rpx;
	}

	.text-area {
		display: flex;
		justify-content: center;
	}

	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}
</style>
