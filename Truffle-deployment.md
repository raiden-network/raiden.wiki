# Deploy Raiden contracts with Truffle.

https://truffle.readthedocs.io/en/develop/

    $ truffle init

`contracts/` - directory where Truffle expects to find solidity contracts.  
`migrations/` - directory to place scriptable deployment files.  
`test/` - location of test files for testing your application and contracts.  
`truffle.js` - your main Truffle configuration file.  

## Settings

`migrations/2_deploy_contracts.js`

    var ChannelManagerLibrary = artifacts.require("./ChannelManagerLibrary.sol");
    var NettingChannelLibrary = artifacts.require("./NettingChannelLibrary.sol");
    var ChannelManagerContract = artifacts.require("./ChannelManagerContract.sol");
    var NettingChannelContract = artifacts.require("./NettingChannelContract.sol");
    var Registry = artifacts.require("./Registry.sol");
    var EndpointRegistry = artifacts.require("./EndpointRegistry.sol");

    module.exports = function(deployer) {

        deployer.deploy(NettingChannelLibrary);
        deployer.link(NettingChannelLibrary, [NettingChannelContract, ChannelManagerLibrary, ChannelManagerContract, Registry]);

        deployer.deploy(ChannelManagerLibrary);
        deployer.link(ChannelManagerLibrary, [ChannelManagerContract, Registry]);

        deployer.deploy(Registry);
        deployer.deploy(EndpointRegistry);


`truffle.js`

    module.exports = {
      networks: {
        "ropsten": {
          host: "178.25.19.88", // Random IP for example purposes (do not use)
          port: 80
          network_id: 3,        // Official Ethereum test network
          gas: 1700000
        }
      }
    };

## Deploy contracts :

    //compile and deploy
    $ truffle migrate --reset
