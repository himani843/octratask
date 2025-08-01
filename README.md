🟨TASK 3 ~ Run Ocs01 Test Contract

✅ STEP 1 ~ Open in Codespace
Go to 👉 https://github.com/octra-labs/ocs01-test
Click the green Code button
Select → Open with Codespaces → + New codespace

✅STEP 2 ~ In the Codespace terminal run these commands
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
```bash
source $HOME/.cargo/env
```
```bash
git clone https://github.com/octra-labs/ocs01-test.git
cd ocs01-test
```
```bash
cargo build --release
```
```bash
# copy contract interface
cp EI/exec_interface.json .
```
✅STEP 3 ~ Create wallet.json  file in ocs01-test { check video }
```bash
{
  "priv": "0xYOUR_PRIVATE_KEY_HERE",
  "addr": "0xYOUR_WALLET_ADDRESS_HERE",
  "rpc": "https://octra.network"
}
```
Rplace your key & wallet add. { check video }
✅STEP 4 ~  STEP 4: Run Octra Test
```bash
./target/release/ocs01-test
```
Start WIth Command 3 & Till End. ok
✅ Join Telegram For Next Update ~ https://t.me/realdrophunter
