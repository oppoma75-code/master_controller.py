# master_controller.py
name: Global_Controller_Pulse on:   schedule:     - cron: '0 */12 * * *' # يعمل كل 12 ساعة تلقائياً jobs:   build:     runs-on: ubuntu-latest     steps:       - uses: actions/checkout@v2       - name: Run Master Logic         run: python master_controller.py
