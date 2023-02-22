# 문제 상황
[issue#6](https://github.com/SEMINSEMINSEMIN/open-market/issues/6)을 해결하는 과정에서, 제품 상세 페이지의 URL 구조를 "/item/:id" 구조로 하기로 했습니다. 그런데 브라우저 주소창에 직접 "localhost:포트번호/item/:id" 을 입력하거나 그 주소인 상태에서 새로고침을 하면 번들링한 결과물이 제대로 불러와지지 않는 문제가 있었습니다.

<p align="center"><img width="700" alt="스크린샷 2023-02-22 오후 7 24 31" src="https://user-images.githubusercontent.com/104843477/220592872-92df6519-bc96-48ca-aec6-830ef6fd5cbe.png"><p>

개발자 도구에서 소스를 보니, 우선 item 폴더가 생겼고 그 아래에 "2"가 있는 형태였습니다. "2" 파일의 경우 devServer의 ```historyApiFallback: true``` 옵션으로 인해 index.html이 불러와져 있었으나, 그 외 번들링된 자바스크립트 파일이나 이미지 파일 등이 불러와지지 않았습니다.

문제 해결 전 webpack.donfig.js 파일은 다음과 같습니다.
```js
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");

module.exports = (env) => {
    const devMode = env.production !== true;
    const baseConfig = {
        mode: devMode ? "development" : "production",
        entry: {
            app: "./src/js/index.js",
        },
        output: {
            filename: devMode ? "[name].js" : "[name].[contenthash].js",
            path: path.resolve(__dirname, "dist"),
            clean: true,
            assetModuleFilename: "assets/[hash][ext][query]",
        },
        devtool: devMode ? "inline-source-map" : "source-map",
        module: {
            rules: [
                {
                    test: /\.js$/,
                    include: path.resolve(__dirname, "src"),
                    use: "babel-loader",
                },
                {
                    test: /\.css$/i,
                    include: path.resolve(__dirname, "src"),
                    use: [
                        devMode ? "style-loader" : MiniCssExtractPlugin.loader,
                        "css-loader",
                    ],
                },
                {
                    test: /\.(png|svg|jpg|jpeg|gif)$/i,
                    type: "asset/resource",
                },
                {
                    test: /\.(woff|woff2|eot|ttf|otf)$/i,
                    type: "asset/resource",
                },
            ],
        },
        plugins: [
            new HtmlWebpackPlugin({
                title: "Open Market",
                template: "./src/index.html",
            }),
        ].concat(devMode ? [] : [new MiniCssExtractPlugin()]),
        optimization: {
            runtimeChunk: "single",
            splitChunks: {
                cacheGroups: {
                    vendor: {
                        test: /[\\/]node_modules[\\/]/,
                        name: "vendors",
                        chunks: "all",
                    },
                },
            },
            usedExports: true,
        },
    };
    if (devMode) {
        const devServer = {
            static: "./dist",
            client: {
                overlay: true,
            },
            open: true,
            historyApiFallback: true,
        };
        return {...baseConfig, devServer};
    } else return baseConfig;
};
```
# 문제 원인
> 참고 사이트:
https://stackoverflow.com/questions/31945763/how-to-tell-webpack-dev-server-to-serve-index-html-for-any-route#answer-50179280

위의 참고 사이트를 보니, output.publicPath를 따로 지정하지 않아 발생한 문제란 것을 알게 되었습니다. output.putblicPath란 번들링된 파일이 **브라우저**에 의해서 접근되어야 하는 경로를 나타냅니다. 앞선 이미지를 보면 ```http://localhost:8086/item/3```을 브라우저 추소장에 입력 후 엔터를 치면, ```runtime.js```등의 파일이 ```http://localhost:8086/item/runtime.js```로 요청이 되는 것을 볼 수 있습니다.
# 문제 해결
output.publicPath를 "/"로 지정해주었습니다.

<p align="center"><img width="922" alt="스크린샷 2023-02-22 오후 8 05 16" src="https://user-images.githubusercontent.com/104843477/220602442-7efec893-badd-4272-bdb8-fb9d39595c16.png"></p>
