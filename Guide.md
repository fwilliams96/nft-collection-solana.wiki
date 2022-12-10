# Front
## Habilitar wallets (archivo _app.js dentro de pages)
Añadir wallets a detectar:
`const wallets = useMemo(() => [new PhantomWalletAdapter()], [network]);`

Mostrar boton conectar:
`const renderNotConnectedContainer = () => (`
    `<div>`
        `<img src="https://media.giphy.com/media/eSwGh3YK54JKU/giphy.gif" alt="emoji" />`
        `<div className="button-container">`
            `<WalletMultiButton className="cta-button connect-wallet-button" />`
        `</div>`
    `</div>`
`);`

Recoger información wallet conectada (archivo index.js de pages):
`const wallet = useWallet();`
`{wallet.publicKey ? "Hello World" : renderNotConnectedContainer()}`

## Llamar a candy machine desde React para recoger información (componente CandyMachine)
`const provider = getProvider();`

`// Get metadata about your deployed candy machine program`
`const idl = await Program.fetchIdl(candyMachineProgram, provider);`

`// Create a program that you can call`
`const program = new Program(idl, candyMachineProgram, provider);`

`// Fetch the metadata from your candy machine`
`const candyMachine = await program.account.candyMachine.fetch(`
	`process.env.NEXT_PUBLIC_CANDY_MACHINE_ID`
`);`

`// Parse out all our metadata and log it out`
`const itemsAvailable = candyMachine.data.itemsAvailable.toNumber();`
`const itemsRedeemed = candyMachine.itemsRedeemed.toNumber();`
`const itemsRemaining = itemsAvailable - itemsRedeemed;`
`const goLiveData = candyMachine.data.goLiveDate.toNumber();`
`const presale =`
`candyMachine.data.whitelistMintSettings &&`
`candyMachine.data.whitelistMintSettings.presale &&`
`(!candyMachine.data.goLiveDate ||`
	`candyMachine.data.goLiveDate.toNumber() > new Date().getTime() / 1000);`

## Mintear NFT (resto de código está en el archivo index.js del componente CandyMachine)
`const mint = web3.Keypair.generate();`

`const userTokenAccountAddress = (await getAtaForMint(mint.publicKey, walletAddress.publicKey))[0];`

`const userPayingAccountAddress = candyMachine.state.tokenMint`
	`? (await getAtaForMint(candyMachine.state.tokenMint, walletAddress.publicKey))[0]`
	`: walletAddress.publicKey;`

`const candyMachineAddress = candyMachine.id;`
`const remainingAccounts = [];`
`const signers = [mint];`
`const cleanupInstructions = [];`
`const instructions = [`
	`web3.SystemProgram.createAccount({`
		`fromPubkey: walletAddress.publicKey,`
		`newAccountPubkey: mint.publicKey,`
		`space: MintLayout.span,`
		`lamports: await candyMachine.program.provider.connection.getMinimumBalanceForRentExemption(MintLayout.span),`
		`programId: TOKEN_PROGRAM_ID,`
	`}),`
	`Token.createInitMintInstruction(TOKEN_PROGRAM_ID, mint.publicKey, 0, walletAddress.publicKey, walletAddress.publicKey),`
	`createAssociatedTokenAccountInstruction(`
		`userTokenAccountAddress,`
		`walletAddress.publicKey,`
		`walletAddress.publicKey,`
		`mint.publicKey`
	`),`
	`Token.createMintToInstruction(TOKEN_PROGRAM_ID, mint.publicKey, userTokenAccountAddress, walletAddress.publicKey, [], 1),`
`];`

## Invocar a la función desde el botón de mintear (index.js del componente CandyMachine)
`<div className="machine-container">`
	`<p>{`Drop Date: ${candyMachine.state.goLiveDateTimeString}`}</p>`
	`<p>{`Items Minted: ${candyMachine.state.itemsRedeemed} / ${candyMachine.state.itemsAvailable}`}</p>`
	`<button className="cta-button mint-button" onClick={mintToken}>`
		`Mint NFT`
	`</button>`
`</div>`

## Incrustar componente CandyMachine en archivo index.js principal de pages
`{/* Render your connect to wallet button right here */}`
`{wallet.publicKey ? <CandyMachine walletAddress={wallet} /> : renderNotConnectedContainer()}`

# Back (metaplex)
## Instalar dependencias
[git Installation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git?utm_source=buildspace.so&utm_medium=buildspace_project)
[node Installation](https://nodejs.org/en/download/?utm_source=buildspace.so&utm_medium=buildspace_project)
[yarn Installation](https://classic.yarnpkg.com/lang/en/docs/install?utm_source=buildspace.so&utm_medium=buildspace_project)
[ts-node Installation](https://www.npmjs.com/package/ts-node#installation?utm_source=buildspace.so&utm_medium=buildspace_project)

### Instalar Solana
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"

Checkear version Solana
solana --version

Cambiar entorno Solana
solana config set --url devnet
solana config get

### Configurando metaplex
Instalar Sugar
1. sudo apt install libudev-dev pkg-config unzip
2. bash <(curl -sSf https://sugar.metaplex.com/install.sh)


## Crear NFTs en local (carpeta assets)
Para ello, seguir el patrón 0.json (con metadata) e imagen 0.png y así.
Ejemplo metadata:
`{`
  `"name": "NAME_OF_NFT",`
  `"symbol": "SYMBOL_OF_NFT",`
  `"description": "Collection of 10 numbers on the blockchain. This is the number 1/10.",`
  `"image": "0.png",`
  `"attributes": [`
    `{`
      `"trait_type": "Number",`
      `"value": "0"`
    `}`
  `],`
  `"properties": {`
    `"files": [`
      `{`
        `"uri": "0.png",`
        `"type": "image/png"`
      `}`
    `],`
  `}`
`}`

## Crear nueva keypair
Passphrase se puede dejar vacia
solana-keygen new --outfile ~/.config/solana/devnet.json

Cambiar configuracion Solana a nuevo keypair
solana config set --keypair ~/.config/solana/devnet.json


## Añadir Sol a la wallet
Ver balance actual
solana balance

Añadir Sol
solana airdrop 2

## Crear archivo config.json
### Metaplex
`{`
  `"price": 0.01,`
  `"number": 3,`
  `"gatekeeper": null,`
  `"creators": [`
    `{`
      `"address": "YOUR_WALLET_ADDRES",`
      `"share": 100`
    `}`
  `],`
  `"solTreasuryAccount": "YOUR_WALLET_ADDRES",`
  `"splTokenAccount": null,`
  `"splToken": null,`
  `"goLiveDate": "2022-05-02T18:00:00+00:00",  // This is to specify when your mint will go live`
  `"endSettings": null,`
  `"whitelistMintSettings": null,`
  `"hiddenSettings": null,`
  `"freezeTime": null,`
  `"uploadMethod": "nft_storage", // This is to specify to use nft.storage to store your images`
  `"retainAuthority": true,`
  `"isMutable": true,`
  `"symbol": "NB",`
  `"sellerFeeBasisPoints": 1,`
  `"awsConfig": null,`
  `"nftStorageAuthToken": "YOUR_NFT_STORAGE_API_KEY",`
  `"shdwStorageAccount": null`
`}`

Generar api key en https://nft.storage/manage/?utm_source=buildspace.so&utm_medium=buildspace_project

### Bundlr
`{`
  `"price": 1.0,`
  `"number": 10,`
  `"gatekeeper": null,`
  `"creators": [`
    `{`
      `"address": "YOUR_WALLET_ADDRES",`
      `"share": 100`
    `}`
  `],`
  `"solTreasuryAccount": "YOUR_WALLET_ADDRES",`
  `"splTokenAccount": null,`
  `"splToken": null,`
  `"goLiveDate": "11 Aug 2022 18:19:16 +0000",`
  `"endSettings": null,`
  `"whitelistMintSettings": null,`
  `"hiddenSettings": null,`
  `"freezeTime": null,`
  `"uploadMethod": "bundlr",`
  `"retainAuthority": true,`
  `"isMutable": true,`
  `"symbol": "TEST",`
  `"sellerFeeBasisPoints": 500,`
  `"awsS3Bucket": null,`
  `"nftStorageAuthToken": null,`
  `"shdwStorageAccount": null`
`}`

## Subir NFTs a nft storage
sugar upload
Se crea fichero cache.json

## Deployar NFTs metaplex (crear candy machine)
sugar deploy

## Verificar creación
sugar verify

## Actualizar colección NFT (al haber modificado config.json)
sugar update
