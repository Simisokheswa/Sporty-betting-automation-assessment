# Sporty-betting-automation-assessment

//Automation .github/workflows/ci.yml
name: Run Tests
on:
push:
branches: [ main ]
pull_request:
branches: [ main ]
jobs:
test:
runs-on: ubuntu-latest
steps:
- name: Checkout repo
uses: actions/checkout@v4
- name: Setup Node
uses: actions/setup-node@v4
with:
node-version: '18'
- name: Install dependencies
run: npm install
- name: Install Playwright Browsers
run: npx playwright install --with-deps
- name: Run API Tests
3
run: npm run test:api
- name: Run E2E Tests
run: npm run test:e2e


//tests/e2e/placeBet.spec.ts
import{test,expect}from'@playwright/test';
import{BetPage}from'../../pages/BetPage';

test('E2E: User can place a successful single bet',async({page})=>{constbetPage=newBetPage(page);
awaitpage.goto('http://localhost:3000');

// Select first match HOME outcomeawaitbetPage.selectFirstMatchHome();
// Enter valid stakeawaitbetPage.enterStake('10.00');
// Capture balance beforeconstbalanceBefore=awaitbetPage.getBalance();
// Place betawaitbetPage.placeBet();
// Verify receipt modalawaitexpect(betPage.receiptModal).toBeVisible();awaitexpect(betPage.receiptModal).toContainText('Bet ID');
// Verify balance updatedconstbalanceAfter=awaitbetPage.getBalance();expect(balanceAfter).toBeLessThan(balanceBefore);
// Close receiptawaitbetPage.closeReceipt();
// Verify bet slip clearedawaitexpect(betPage.betSlip).toBeEmpty();
});

//pages/BetPage.ts
import{Page,Locator}from'@playwright/test';
exportclassBetPage
{readonlypage:Page;

readonlystakeInput:Locator;
readonlyplaceBetButton:Locator;
readonlyreceiptModal:Locator;
readonlybetSlip:Locator;
readonlybalance:Locator;

constructor(page:Page){
this.page=page;
this.stakeInput=page.locator('[data-testid="stake-input"]');
this.placeBetButton=page.locator('button:has-text("Place Bet")');
this.receiptModal=page.locator('[data-testid="receipt-modal"]');
this.betSlip=page.locator('[data-testid="bet-slip"]');
this.balance=page.locator('[data-testid="balance"]');
}
asyncselectFirstMatchHome(){
awaitthis.page.locator('[data-testid="odds-home"]').first().click();
}
asyncenterStake(amount:string){awaitthis.stakeInput.fill(amount);
}
asyncplaceBet(){awaitthis.placeBetButton.click();
}
asyncgetBalance():Promise<number>{consttext=awaitthis.balance.innerText();
returnparseFloat(text.replace('â¬',''));}asynccloseReceipt(){awaitthis.page.locator('button:has-text("Close")').click();
}
}

//tests/api/placeBet.validation.spec.ts
importrequestfrom'supertest';
constBASE_URL='http://localhost:3000';
describe('POST /api/place-bet - Validation',()=>{
it('should reject stake below minimum (â¬1.01)',async()=>{
constresponse=awaitrequest(BASE_URL)
.post('/api/place-bet').set('x-user-id','test-user-123')
.send({
matchId:'valid-match-id',selection:'HOME',stake:1.00});
expect(response.status).toBe(422);
expect(response.body).toHaveProperty('message');});

