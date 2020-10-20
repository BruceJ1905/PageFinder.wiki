Welcome to the PageFinder wiki!

How to use ?  
# 1. project build.gradle 
    repositories {
		## google()
		jcenter()
                maven { url 'https://jitpack.io' }
    }

# 2. app build.gradle 

    implementation 'com.github.BruceJ1905:PageFinder:1.0.4'

# 3. Application onCreate
    PageFinder.init(this, BuildConfig.DEBUG);

=============================

Then filter log "PageFinder"
You can get every launched activity or fragment Class name.