<template>
  <view class="auth-page">
    <!-- 顶部导航栏 -->
    <su-navbar title="会员登录" :is-back="true" :custom-back="onBack" />

    <!-- 主要内容区域 -->
    <view class="auth-content">
      <!-- 品牌Logo区域 -->
      <view class="brand-section">
        <image class="brand-logo" src="/static/img/shop/logo.png" mode="aspectFit" />
        <text class="brand-name">居相轻奢饰品</text>
      </view>

      <!-- 授权说明 -->
      <view class="auth-info">
        <text class="auth-title">该程序将获取以下授权：</text>
        <text class="auth-desc">获得您的公开信息（昵称、头像等）</text>
      </view>

      <!-- 登录按钮区域 -->
      <view class="auth-buttons">
        <!-- 手机号快捷登录 -->
        <button
          class="auth-btn primary-btn"
          :class="{ disabled: !state.agreed }"
          :disabled="!state.agreed"
          open-type="getPhoneNumber"
          @getphonenumber="onPhoneLogin"
        >
          手机号快捷登录/注册
        </button>

        <!-- 暂不登录 -->
        <button class="auth-btn secondary-btn" @tap="onCancelLogin">
          暂不登录
        </button>
      </view>

      <!-- 用户协议 -->
      <view class="agreement-section">
        <view class="agreement-item" @tap="toggleAgreement">
          <view class="checkbox" :class="{ checked: state.agreed }">
            <text v-if="state.agreed" class="check-icon">✓</text>
          </view>
          <text class="agreement-text">
            我已阅读并同意
            <text class="link" @tap.stop="viewProtocol('用户服务协议')">《用户服务协议》</text>
            和
            <text class="link" @tap.stop="viewProtocol('隐私协议')">《隐私协议》</text>
          </text>
        </view>
      </view>
    </view>

    <!-- 底部安全区域 -->
    <view class="safe-area-bottom" />
  </view>
</template>

<script setup>
import { reactive } from 'vue';
import { onLoad } from '@dcloudio/uni-app';
import sheep from '@/sheep';
import AuthApi from '@/sheep/api/member/auth';

// 页面状态
const state = reactive({
  agreed: false, // 是否同意协议
  returnUrl: '', // 返回地址
});

// 页面加载
onLoad((options) => {
  // 保存返回地址
  state.returnUrl = options?.returnUrl || '';
});

// 返回上一页
const onBack = () => {
  // 尝试返回上一页，如果没有上一页则返回首页
  const pages = getCurrentPages();
  if (pages.length > 1) {
    uni.navigateBack({
      delta: 1,
    });
  } else {
    uni.switchTab({
      url: '/pages/index/index',
    });
  }
};

// 切换协议同意状态
const toggleAgreement = () => {
  state.agreed = !state.agreed;
};

// 查看协议
const viewProtocol = (title) => {
  sheep.$router.go('/pages/public/richtext', {
    title,
  });
};

// 手机号快捷登录
const onPhoneLogin = async (e) => {
  // 检查是否同意协议
  if (!state.agreed) {
    sheep.$helper.toast('请先阅读并同意用户协议和隐私协议');
    return;
  }

  // 检查用户是否同意授权
  if (e.detail.errMsg !== 'getPhoneNumber:ok') {
    sheep.$helper.toast('需要授权手机号才能登录');
    return;
  }

  // 获取登录code
  const loginRes = await uni.login({ provider: 'weixin' });
  if (loginRes.errMsg !== 'login:ok') {
    sheep.$helper.toast('登录失败，请重试');
    return;
  }

  // 调用后端登录接口
  const res = await AuthApi.weixinMiniAppLogin(
    e.detail.code,
    loginRes.code,
    'default'
  );

  if (res.code === 0) {
    // 保存token并更新登录状态
    sheep.$store('user').setToken(res.data.accessToken, res.data.refreshToken);

    sheep.$helper.toast('登录成功');

    // 跳转到返回地址或首页
    if (state.returnUrl) {
      uni.navigateTo({
        url: state.returnUrl,
      });
    } else {
      uni.switchTab({
        url: '/pages/index/index',
      });
    }
  }
};

// 暂不登录
const onCancelLogin = () => {
  // 尝试返回上一页，如果没有上一页则返回首页
  const pages = getCurrentPages();
  if (pages.length > 1) {
    uni.navigateBack({
      delta: 1,
    });
  } else {
    uni.switchTab({
      url: '/pages/index/index',
    });
  }
};
</script>

<style lang="scss" scoped>
.auth-page {
  min-height: 100vh;
  background-color: #ffffff;
}

.auth-content {
  padding: 40rpx 60rpx;
}

// 品牌区域
.brand-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 60rpx;
  margin-bottom: 60rpx;

  .brand-logo {
    width: 120rpx;
    height: 120rpx;
    margin-bottom: 20rpx;
  }

  .brand-name {
    font-size: 36rpx;
    font-weight: 500;
    color: #333333;
  }
}

// 授权说明
.auth-info {
  margin-bottom: 80rpx;
  padding: 0 20rpx;

  .auth-title {
    display: block;
    font-size: 28rpx;
    color: #666666;
    margin-bottom: 10rpx;
  }

  .auth-desc {
    display: block;
    font-size: 26rpx;
    color: #999999;
  }
}

// 登录按钮
.auth-buttons {
  margin-bottom: 40rpx;
}

.auth-btn {
  width: 100%;
  height: 90rpx;
  line-height: 90rpx;
  border-radius: 45rpx;
  font-size: 30rpx;
  font-weight: 500;
  margin-bottom: 30rpx;

  &::after {
    border: none;
  }
}

.primary-btn {
  background-color: #1a1a1a;
  color: #ffffff;

  &.disabled {
    background-color: #cccccc;
    color: #ffffff;
  }
}

.secondary-btn {
  background-color: #ffffff;
  color: #333333;
  border: 2rpx solid #333333;
}

// 用户协议
.agreement-section {
  margin-bottom: 40rpx;

  .agreement-item {
    display: flex;
    align-items: flex-start;
  }

  .checkbox {
    width: 32rpx;
    height: 32rpx;
    border: 2rpx solid #999999;
    border-radius: 50%;
    margin-right: 16rpx;
    margin-top: 4rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;

    &.checked {
      background-color: #1a1a1a;
      border-color: #1a1a1a;
    }

    .check-icon {
      color: #ffffff;
      font-size: 20rpx;
    }
  }

  .agreement-text {
    font-size: 26rpx;
    color: #666666;
    line-height: 1.6;

    .link {
      color: #1a1a1a;
      font-weight: 500;
    }
  }
}

// 底部安全区域
.safe-area-bottom {
  height: calc(constant(safe-area-inset-bottom));
  height: calc(env(safe-area-inset-bottom));
}
</style>