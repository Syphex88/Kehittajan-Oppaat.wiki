# Lokaalin HTML5/JavaScript kehitysympäristön luominen Webpackilla

Internetissä on paljon hyviä ympäristöjä web-sovelluskehitykseen, mutta aina se ei miellytä, varsinkin kun se vaatii internet yhteyden. Tässä ohjeessa käymme läpi miten rakennetaan lokaali ympäristö tyhjästä hyödyntäen Webpackia



## Asennettavat ohjelmat

- [Git](https://git-scm.com) Versionhallintaa varten
- [NodeJS](https://nodejs.org/en/download) tarvitaan paketinhallintaa ja lokaalia serveriä varten
- [Yarn](https://yarnpkg.com/lang/en/) paketinhallintaan



### IDE

[Visual Studio Code](https://code.visualstudio.com/download) 

VSCode on Microsoftin kehittämä ilmainen, kehittäjien suosima IDE, joka on laajennustensa ansiosta yksi mukautuvimpia koodi-editoreita.



## 1. Hakemiston initialisoiminen

Käytämme Yarnia hallitsemaan käyttämiämme paketteja, joten ajetaan valitsemassamme hakemistossa init komento:

```
yarn init
```



Yarn kyselee sinulta kysymyksiä package.json tiedostoa varten:

```
question name (projektisi):
question version (1.0.0):
question description: sovelluksesi kuvaus
question entry point (index.js):
repository url: https://www.github.com/Syphex88/.......
question author: Panu Siik
question licence (MIT):
question private:
```

Kaikkiin kysymyksiin ei tarvitse vastata, jos ei halua.

sinulle ilmestyi package.json joka sisältää juuri antamisi tiedot.



Lisätään hakemistoon seuraavat asiat jo valmiiksi:



**kaksi kansiota:**

src/

assets/



**kolme tiedostoa:**

src/index.js

src/viesti.js



**yksi tiedosto hakemiston juureen**

index.html



projektikansiosi rakenteen pitäisi nyt olla:

```
assets/

src/

	index.js

	viesti.js

index.html

package.json
 
```

## Pakettien / riippuvuuksien asentaminen

Meidän tarvitsee asentaa Webpack ja Babel kehitysympäristöömme jotta saamme hommat pyörimään:

```
yarn add --dev webpack@^3.0.0
```

--dev tai -D kertoo Yarnille että kyseessä on ns. development riippuvuus.



Seuraavaksi lataamme babel-loaderin:

```
yarn add --dev babel-loader@^7.0.0
```

babel loader herjaa seuraavaksi että siltä puuttuu riippuvuus, eli asennetaan myöskin babel-core:

```
yarn add --dev babel-core@^6
```

babelille syötetään myöhemmin ohjeita presetin muodossa, joten tarvitsemme paketin sitä varten:

```
yarn add --dev babel-preset-env
```



Nyt on kaikki tarvittavat paketit haettu. Tämän lisäksi voidaan ladata omaan projektiin liittyviä paketteja, mutta tässä esimerkissä käydään läpi vain ympäristön pystytys.



## Webpackin konfigurointi

Seuraavaksi luomme ```webpack.config.js``` tiedoston ja alamme rakentamaan sitä tyhjästä. Aloitamme määrittelemällä mikä tiedosto on projektimme entry.

```javascript
const path = require('path');

module.exports = {
  entry: {
    app: './src/index.js'
  },

  output: {
    path: path.resolve(__dirname, 'build'),
    filename: 'app.bundle.js'
  },

  module: {
    rules: [
      {
        test: /\.js$/,
        include: path.resolve(__dirname, 'src/'),
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['env']
          }
        }
      }
    ]
  },
}
```



### devServerin asennus

jotta saamme developer serverin pyörimään, tarvitsemme sitä varten webpack-dev-server paketin:

```
yarn add --dev webpack-dev-server@^2.0.0
```



meidän täytyy lisätä webpack.config.js tiedostoon ohjeistus siitä mitä kansiota devServeri käyttää:

```javascript
const path = require('path');

module.exports = {
    entry: {
        app: './src/index.js
    },
    
    output: {
        path: path.resolve(__dirname, 'build'),
        filename: 'app.bundle.js'
    },
    
    module: {
        rules: [
            test: /\.js$/,
            include: path.resolve(__dirname, 'src/')
            use: {
                loader: 'babel-loader',
                options: {
                    presets: ['env']
                }
            }
        ]
    },
    
    devServer: {
        port: process.env.PORT || 3000,
    	contentBase: path.resolve(__dirname, 'build'),
    	historyApiFallback: true
    }
}

```



Emme ole vielä luoneet mitään .js tai .html tiedostoja, mutta jo etukäteen kerrotaan webpackille että sen tulee kopioida tiedosto build/ kansioon joka kerta kun se kokoaa koodimme. Tarvitsemme tätäkin varten pluginin Webpackille:

```
yarn add --dev copy-webpack-plugin
```



Lisätään ohjeita kopioimista varten webpack.config.js tiedostoon:

```javascript
const path = require('path');
const CopyWebpackPlugin = require('copy-webpack-plugin');


module.exports = {
    entry: {
        app: './src/index.js',
        'production-dependencies': ['jokin paketti']
    },
    
    output: {
        path: path.resolve(__dirname, 'build'),
        filename: 'app.bundle.js'
    },
    
    module: {
        rules: [
            test: /\.js$/,
            include: path.resolve(__dirname, 'src/')
            use: {
                loader: 'babel-loader',
                options: {
                    presets: ['env']
                }
            }
        ]
    },
    
    devServer: {
        port: process.env.PORT || 3000,
    	contentBase: path.resolve(__dirname, 'build'),
    	historyApiFallback: true
    },
    
    plugins: [
        new CopyWebpackPlugin([
            {
                from: path.resolve(__dirname, 'index.html'),
                to: path.resolve(__dirname, 'build')
            },
            {
                from: path.resolve(__dirname, '**', '*'),
                to: path.resolve(__dirname, 'build')
            }
        ]),
    ],
}


```



Kokeillaan toimiiko. Laitetaan luomiimme tyhjiin tiedostoihin sisältöä.



src/viesti.js

```javascript
export function naytaViesti(viestiTeksti) {
  const viestiElementti = document.createElement('div');
  viestiElementti.textContent = viestiTeksti;
  document.body.appendChild(viestiElementti);
}
```



src/index.js:

```javascript
import { naytaViesti } from './viesti';

naytaViesti('testiviesti');
```





luodaan HTML tiedosto hakemistomme roottiin:

```html
<html>
	<head>
	</head>
	<body>
		<script src="app.bundle.js"></script>
	</body>
</html>
```



kootaan tiedostot build kansioon:

```
yarn run webpack
```



pyöräytetään devServer käyntiin:

```
yarn run webpack-dev-server
```



mene osoitteeseen localhost:3000 ja sinulla pitäisi näkyä valkoinen sivu jossa lukee 'testiviesti'



kun meillä on käytössä jotain omaan projektiin liittyviä riippuvuuksia, meidän on hyvä luoda niille oma erillinen bundle. Tätä varten Webpackissa on sisäänrakennettu plugini jonka nimi on CommonsChunkPlugin. 

Esimerkissä käytetään production dependencynä Phaser-pakettia, joka vaatii myös omanlaistaan käsittelyä webpackissa.

```javascript
const path = require('path')
const CopyWebpackPlugin = require('copy-webpack-plugin')
const webpack = require('webpack')

module.exports = {
  entry: {
    app: './src/index.js',
    'production-dependencies': ['jokin moduuli']
  },

  output: {
    path: path.resolve(__dirname, 'build'),
    filename: 'app.bundle.js'
  },

  module: {
    rules: [
      {
        test: /\.js$/,
        include: path.resolve(__dirname, 'src/'),
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['env']
          }
        }
      }
    ]
  },

  devServer: {
    port: process.env.PORT || 3000,
    contentBase: path.resolve(__dirname, 'build'),
    historyApiFallback: true
  },

  plugins: [
    new CopyWebpackPlugin([
      {
        from: path.resolve(__dirname, 'index.html'),
        to: path.resolve(__dirname, 'build')
      },
      {
        from: path.resolve(__dirname, 'assets', '**', '*'),
        to: path.resolve(__dirname, 'build')
      }
    ]), 
    new webpack.optimize.CommonsChunkPlugin({ 
      name: 'production-dependencies',
      filename: 'production-dependencies.bundle.js'
    })
  ]
}



```

