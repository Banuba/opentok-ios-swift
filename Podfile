source 'https://github.com/sdk-banuba/banuba-sdk-podspecs.git'

platform :ios, '15.0'
use_frameworks!

target 'Video-Transformers' do
  pod 'OTXCFramework', '2.26.0'
  pod 'BanubaSdk', '1.18.5'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      minimum = config.build_settings.fetch('IPHONEOS_DEPLOYMENT_TARGET', '0')
      if Gem::Version.new(minimum) < Gem::Version.new('15.0')
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
