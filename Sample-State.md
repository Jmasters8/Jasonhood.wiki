<div align="center"><img src="https://i.imgur.com/cMynE7z.jpg" width="500"></div>

```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Martin Masters",
        email: "iluvpupperonis82@aol.com",
        buyingPower: 8
      },
      112: {
        id: 112,
        name: "Chip Norman",
        email: "fritosdude@netscape.net",
        buyingPower: 1000000
      }
    },
    stocks: {
      39: {
        id: 39,
        name: "Li Auto Inc",
        ticker: "LI",
        price: 23.28,
        description: "Li Auto, Inc. designs, develops, manufactures and sells 
                      premium smart electric sport utility vehicle (SUV) energy vehicle. 
                      It provides safe, convenient, and cost-effective mobility solutions to 
                      families. The firm's models include Li ONE & EREV. The company was founded 
                      by Xiang Li , Yanan Shen, Tie Li , Donghui Ma in April 2015 and is headquartered in Beijing, China."
      },
      3: {
        id: 3,
        name: "Facebook",
        ticker: "FB",
        description: "Facebook, Inc. operates as a social networking company worldwide. The company engages in the development
                     of social media applications for people to connect through mobile devices, personal computers, and other surfaces. It 
                     enables users to share opinions, ideas, photos, videos, and other activities online. The firm's products include Facebook,
                     Instagram, Messenger, WhatsApp, and Oculus. The company was founded by Mark Elliot Zuckerberg, Dustin Moskovitz, Chris R. Hughes,
                     Andrew McCollum, and Eduardo P. Saverin on February 4, 2004 and is headquartered in Menlo Park, CA."
      }
    },
    cryptocurrency: {
      2: {
        id: 2,
        name: "Ethereum",
        ticker: "Eth"
      }
    }
  },
  ui: {
    nightMode: true/false,
  },
  errors: {
    login: ["Unable to log in with provided credentials."],
    stockShowPage: ["You don’t have enough buying power for this order.", "Your order must be for at least $1.00"]
  },
  session: {
    currentUserId: 1
  }
}
```