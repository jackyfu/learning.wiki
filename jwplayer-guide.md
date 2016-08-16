## Login https://dashboard.jwplayer.com  username:fuqiwei@youxiduo.com passpword:Idonnottellyou.

## Set refererence  https://developer.jwplayer.com/jw-player/docs/developer-guide/customization/configuration-reference/#setup

`<link href="/static/share/jwplayer/skins/five.css" rel="stylesheet" type="text/css">`
`<script src="http://cdn.bootcss.com/jquery/1.9.1/jquery.min.js"></script>`
`<script src="/static/share/jwplayer/jwplayer.js"></script>`
`<div style="position:relative;" id="player"></div>`

`<script type="text/javascript">`

	`var vdo_src = "{!! $video['src'] !!}";`
	 `if ( vdo_src == '')`
	 `{`
		`$("#player").html('<img class="pure-img" src="{!!$video['screen']!!}"><div style="position:absolute;left:40%;top:40%;z-indent:2;color:#888;font-weight:bold; background-color:#ffffff; opacity:0.9 ;filter:alpha(Opacity=40);"><button class="pure-button pure-button-active">直播已结束</button></div>');`
	 `}else{`
			`var playerInstance = jwplayer("player");`
			`playerInstance.setup({`
					`file: "{!! $video['src'] !!}",`
					`flashplayer:"/static/share/jwplayer/jwplayer.flash.swf",`
					`//logo 跳转地址`
					`aboutlink: "http://www.shihou.tv",`
					`height: '320',`
					`width: '100%',`
					`//视频封面 截图`
					`image:"{!!$video['screen']!!}",`
					`//自动播放`
					`autostart:true,`
					`controls:false,`
					`//是否重复播放`
					`repeat:true,`
					`hlslabels:{`
						`//视频质量`
						 `"2500":"High",`
						 `"1000":"Medium"`
					`},`
					 `rtmp: {`
					 `//缓存`
						`bufferlength: 0.1`
					`},`
					`skin: {`
					`name: "glow"`
					`},`
					`key:"pD6wiYpdEhZzSE4fyQ+kVC8coCFDOy29DPmk6w=="`
				`});`
	 `}`


	
`</script>`