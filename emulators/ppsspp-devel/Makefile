PORTNAME=	ppsspp
PORTVERSION=	2.0.2.34.ge766734
CATEGORIES=	emulators

MAINTAINER=	kreinholz@gmail.com
COMMENT?=	PSP emulator in C++ with dynarec JIT for x86, ARM, MIPS
WWW=		https://www.ppsspp.org/

LICENSE=	GPLv2+ BSD3CLAUSE
LICENSE_COMB=	multi
LICENSE_FILE=	${WRKSRC}/LICENSE.TXT

# Bi-endian architectures default to big for some reason
NOT_FOR_ARCHS=	powerpc powerpc64 powerpcspe
NOT_FOR_ARCHS_REASON=	only little-endian is supported, see \
		https://github.com/hrydgard/ppsspp/issues/8823

BUILD_DEPENDS=	rapidjson>0:devel/rapidjson \
		curl>0:ftp/curl
LIB_DEPENDS=	libchdr.so:devel/libchdr \
		libfreetype.so:print/freetype2 \
		libfribidi.so:converters/fribidi \
		libminiupnpc.so:net/miniupnpc \
		libopenxr_loader.so:graphics/openxr \
		libpng.so:graphics/png \
		libsnappy.so:archivers/snappy \
		libzip.so:archivers/libzip \
		libzstd.so:archivers/zstd
RUN_DEPENDS=	xdg-open:devel/xdg-utils

USES=		cmake compiler:c++11-lib gl localbase:ldflags pkgconfig

USE_GITHUB=	yes
GH_ACCOUNT=	hrydgard
GH_PROJECT=	ppsspp
GH_TAGNAME=	e766734
GH_TUPLE?=	libretro:libretro-common:4ed412f88fedd38750c898f75178b4f7d15274fb:libretrocommon/libretro/libretro-common \
		Kingcom:armips:v0.11.0-219-g62adab4:armips/ext/armips \
		hrydgard:glslang:2.3-3991-g50e0708e:glslang/ext/glslang \
		KhronosGroup:SPIRV-Cross:f11ba9f0b21ba8fc15153d50a2a1ae31ab1cf8f7:SPIRVCross/ext/SPIRV-Cross \
		unknownbrackets:ppsspp-debugger:9776332f720c854ef26f325a0cf9e32c02115a9c:ppssppdebugger/assets/debugger \
		google:cpu_features:v0.4.1-211-gfd4ffc1:cpu_features/ext/cpu_features \
		RetroAchievements:rcheevos:v12.4.0-45-geea6461:rcheevos/ext/rcheevos \
		hrydgard:ppsspp-lua:7648485f14e8e5ee45e8e39b1eb4d3206dbd405a:ppsspplua/ext/lua \
		hrydgard:nanosvg:478dbb8f7ed11c3d9b20b3986a8ee2283f483ef7:nanosvg/ext/nanosvg \
		Kethen:aemu_postoffice:530b83579ca555b8ed8a01b787207aadb4933dba:aemu_postoffice/ext/aemu_postoffice \
		Kingcom:filesystem:v1.1.2-171-g3f1c185:filesystem/ext/armips/ext/filesystem
USE_GL=		glew opengl
CMAKE_ON=	${FREETYPE LIBCHDR LIBZIP MINIUPNPC RAPIDJSON SNAPPY \
		ZSTD:L:S/^/USE_SYSTEM_/} USE_VULKAN_DISPLAY_KHR
CMAKE_OFF=	USE_DISCORD USE_SYSTEM_FFMPEG
LDFLAGS+=	-Wl,--as-needed # ICE/SM/X11/Xext

PPSSPP_SLAVE?=	no
.if ${PPSSPP_SLAVE} == libretro
CMAKE_ON+=	LIBRETRO
PKGMESSAGE=
PLIST_SUB=	LIBRETRO="" \
		PPSSPP="@comment "
.else
USES+=			desktop-file-utils elfctl shared-mime-info sdl
USE_SDL=		sdl3 ttf3
ELF_FEATURES=		+wxneeded:PPSSPPSDL
CONFLICTS_INSTALL=	${PORTNAME}-*
DESKTOP_ENTRIES=	"PPSSPP" \
			"" \
			"${PORTNAME}" \
			"${PORTNAME} %f" \
			"Game;" \
			""

PLIST_SUB=	LIBRETRO="@comment " \
		PPSSPP=""
PORTDATA=	assets

OPTIONS_DEFINE=		VULKAN
OPTIONS_DEFAULT=	VULKAN
VULKAN_DESC=		Vulkan renderer
VULKAN_RUN_DEPENDS=	${LOCALBASE}/lib/libvulkan.so:graphics/vulkan-loader
.endif

EXTRACT_AFTER_ARGS=	${libzip zlib:L:S,^,--exclude ,} \
			--no-same-owner --no-same-permissions

post-patch:
	@${REINPLACE_CMD} -e 's/Linux/${OPSYS}/' ${WRKSRC}/assets/gamecontrollerdb.txt
	@${REINPLACE_CMD} -e 's,/usr/share,${PREFIX}/share,' ${WRKSRC}/UI/NativeApp.cpp

.if ${PPSSPP_SLAVE} == libretro
do-install:
	@${MKDIR} ${STAGEDIR}${PREFIX}/lib/libretro
	${INSTALL_LIB} ${BUILD_WRKSRC}/lib/${PORTNAME}_libretro.so \
		${STAGEDIR}${PREFIX}/lib/libretro/
	${RM} -r ${applications icons mime ${PORTNAME}:L:S|^|${STAGEDIR}${PREFIX}/share/|}
.else
post-install:
	${MV} ${STAGEDIR}${PREFIX}/bin/PPSSPPSDL ${STAGEDIR}${PREFIX}/bin/${PORTNAME}
.endif

.include <bsd.port.mk>
