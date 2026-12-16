# Changelog

## [0.1.4] — 2026-12-16

### Added
- `MarketService.getConnectionLimit(...)`
- `FiatService.getCardLimit(...)`
- `FiatService.listCard(...)`
- `SpotMarginService.queryFixedBorrowPenaltyInterest(...)`
- `SpotMarginService.cancelFixedBorrowOrderPost(...)`
- `SpotMarginService.getTradeAutoRepay(...)`
- `SpotMarginService.setTradeAutoRepay(...)`

## [0.1.3] — 2026-11-19

### Changed

- Republish the `0.1.2` release contents after migrating npm authentication to
  GitHub Actions trusted publishing with provenance.

## [0.1.2] — 2026-10-27

### Added
- `SpreadTradeService.getSpreadInstrumentsInfo(...)`
- `SpreadTradeService.getSpreadOrderbook(...)`
- `SpreadTradeService.getSpreadRecentTrades(...)`
- `SpreadTradeService.getSpreadTickers(...)`
- `SpreadTradeService.amendSpreadOrder(...)`
- `SpreadTradeService.cancelAllSpreadOrders(...)`
- `SpreadTradeService.cancelSpreadOrder(...)`
- `SpreadTradeService.createSpreadOrder(...)`
- `SpreadTradeService.getSpreadOpenOrders(...)`
- `SpreadTradeService.getSpreadOrderHistory(...)`
- `SpreadTradeService.getSpreadTradeHistory(...)`
- `SpreadTradeService.getSpreadMaxQty(...)`
- `StrategyService.createStrategy(...)`
- `StrategyService.queryOrderList(...)`
- `StrategyService.queryList(...)`
- `StrategyService.stopStrategy(...)`
- `FiatService.queryBalance(...)`
- `FiatService.queryCoinList(...)`
- `FiatService.queryTradeHistory(...)`
- `FiatService.applyQuote(...)`
- `FiatService.getReferencePrice(...)`
- `FiatService.confirmQuote(...)`
- `FiatService.queryTrade(...)`
- `SpotXService.getLaunchpoolProjectList(...)`
- `SpotXService.getLaunchpoolUserActivityLog(...)`
- `SpotXService.getLaunchpoolUserCurrentStaking(...)`
- `SpotXService.getLaunchpoolUserHistory(...)`
- `SpotXService.getPuzzleProjectList(...)`
- `SpotXService.getTokenSplashProjectList(...)`
- `SpotXService.getTokenSplashUserActivityParams(...)`
- `EventService.getEcOrderHistory(...)`
- `EventService.getEcActiveOrders(...)`
- `EventService.getEcPositionInfo(...)`
- `EventService.getEcSettlements(...)`
- `EventService.getEcTradeHistory(...)`
- `PreUpgradeService.getTransactionLog(...)`
- `PreUpgradeService.getDeliveryRecord(...)`
- `PreUpgradeService.getSettlementRecord(...)`
- `PreUpgradeService.getClosedPnl(...)`
- `PreUpgradeService.getExecutionList(...)`
- `PreUpgradeService.getOrderHistory(...)`
- `ReferralService.getCampaignRewards(...)`
- `ReferralService.getCommissionRecords(...)`
- `ReferralService.getUserIdentityProfile(...)`
- `ReferralService.getUserInvitations(...)`
- `TaxService.batchCreateTaxReports(...)`
- `TaxService.batchQueryTaxReports(...)`

### Fixed

- Classify expired API key responses (`retCode` `33004`) as `BybitAuthError`.
- Update `follow-redirects` to `1.16.2` to resolve high-severity credential-header vulnerabilities.
- Align Spread Trade, Strategy, and Fiat request types with the documented parameter requirements.
- Allow one-time POV requests (`interval: 0`) without a quantity or duration stop condition.

### Compatibility

- Retained the generated method names as deprecated aliases.

## [0.1.1] — 2026-10-09

### Added
- `AccountService.demoApplyMoney(...)`
- `AccountService.getOptionAssetInfo(...)`
- `AccountService.getPayInfo(...)`
- `AccountService.getTradeInfoForAnalysis(...)`
- `AlphaService.getLpOrderList(...)`
- `AlphaService.getLpPayTokenList(...)`
- `AlphaService.getLpPayTokenPrice(...)`
- `AlphaService.getLpPoolInfo(...)`
- `AlphaService.getLpPoolList(...)`
- `AlphaService.getLpPositionList(...)`
- `AlphaService.executeLpRedeem(...)`
- `AlphaService.executeLpStake(...)`
- `AlphaService.executePredictionBuy(...)`
- `AlphaService.getPredictionEngineStatus(...)`
- `AlphaService.getPredictionEventDetail(...)`
- `AlphaService.getPredictionOrderBook(...)`
- `AlphaService.getPredictionOrderEstimate(...)`
- `AlphaService.getPredictionOrderList(...)`
- `AlphaService.getPredictionPayTokenList(...)`
- `AlphaService.getPredictionPortfolioSummary(...)`
- `AlphaService.getPredictionPositionHistory(...)`
- `AlphaService.getPredictionPositionList(...)`
- `AlphaService.getPredictionPriceHistory(...)`
- `AlphaService.executePredictionSell(...)`
- `AlphaService.getPredictionSideMarketList(...)`
- `AlphaService.getPredictionGroupStageDetail(...)`
- `AlphaService.getPredictionMatchList(...)`
- `AlphaService.getPredictionTimelineStages(...)`
- `AlphaService.getPredictionTokenPrice(...)`
- `AlphaService.getAssetDetail(...)`
- `AlphaService.getAssetList(...)`
- `AlphaService.getBizTokenDetails(...)`
- `AlphaService.getBizTokenList(...)`
- `AlphaService.getBizTokenPriceList(...)`
- `AlphaService.getOrderList(...)`
- `AlphaService.getPayTokenList(...)`
- `AlphaService.executePurchase(...)`
- `AlphaService.getTradeQuote(...)`
- `AlphaService.executeRedeem(...)`
- `AssetService.getOverview(...)`
- `AssetService.smallAssetQuote(...)`
- `AssetService.smallAssetConvert(...)`
- `AssetService.getSmallAssetConvertOrder(...)`
- `AssetService.getSmallAssetList(...)`
- `AssetService.setDefaultDepositToAccount(...)`
- `AssetService.limitOrderCallback(...)`
- `AssetService.coinConvertLimitQuery(...)`
- `AssetService.getOrderFromOpen(...)`
- `AssetService.getPortfolioMargin(...)`
- `AssetService.getTotalMembersAssets(...)`
- `AssetService.transferSubMemberSave(...)`
- `AssetService.getWithdrawAddresses(...)`
- `AssetService.getVaspList(...)`
- `CryptoLoanService.getFixedAvailableInventory(...)`
- `CryptoLoanService.getFlexibleAvailableInventory(...)`
- `EarnService.listAutoSavings(...)`
- `EarnService.editEarnAutoSavings(...)`
- `LendingService.insLoanAssociationUid(...)`
- `LendingService.insLoanCoinDeltaAmount(...)`
- `LendingService.insLoanDelayLiqStatus(...)`
- `LendingService.insLoanEnsureTokens(...)`
- `LendingService.insLoanEnsureTokensConvert(...)`
- `LendingService.insLoanGetLoanOrder(...)`
- `LendingService.insLoanLtvConvert(...)`
- `LendingService.insLoanProductInfos(...)`
- `LendingService.insLoanRepaidHistory(...)`
- `LendingService.insLoanRepayLoan(...)`
- `MarketService.getNewDeliveryPrice(...)`
- `MarketService.getOptionBaseCoins(...)`
- `PositionService.getSymbolInfo(...)`
- `SpotMarginService.getTradeCoinState(...)`
- `SpotMarginService.queryFixedAvailableInventory(...)`
- `SpotMarginService.accountFixedBorrow(...)`
- `SpotMarginService.queryFixedBorrowContracts(...)`
- `SpotMarginService.queryFixedBorrowOrders(...)`
- `SpotMarginService.queryFixedBorrowMarket(...)`
- `SpotMarginService.renewFixedBorrow(...)`
- `SpotMarginService.getTradeFlexibleAvailableInventory(...)`
- `SpotMarginService.getTradeAutoRepayMode(...)`
- `SpotMarginService.queryBorrowLiability(...)`
- `SpotMarginService.getTradeMaxBorrowable(...)`
- `SpotMarginService.getTradeRepaymentAvailableAmount(...)`
- `SpotMarginService.setAutoRepayMode(...)`
- `SpotMarginService.spotMarginSetLeverage(...)`
- `SpotMarginService.getTradeState(...)`
- `SpotMarginService.spotMarginSwitchMode(...)`
- `UserService.queryReferralCode(...)`

### Fixed
- Align Alpha prediction, LP, and trade request fields and TypeScript types with the documented API contracts.
- Serialize GET array parameters as repeated query keys so Auto Savings sends and signs `coins=BTC&coins=ETH`.
- Correct API documentation links for newly added service methods.

## [0.1.0] — 2026-07-17

### Added
- `AccountService.batchSetCollateral(...)`
- `AccountService.getAccountInfo(...)`
- `AccountService.getAccountInstruments(...)`
- `AccountService.getBorrowHistory(...)`
- `AccountService.getCollateralInfo(...)`
- `AccountService.getDcpInfo(...)`
- `AccountService.getFeeRate(...)`
- `AccountService.getMmpState(...)`
- `AccountService.getSmpGroup(...)`
- `AccountService.getTransactionLog(...)`
- `AccountService.getTransferableAmount(...)`
- `AccountService.getUserSettings(...)`
- `AccountService.getWalletBalance(...)`
- `AccountService.manualBorrow(...)`
- `AccountService.manualRepay(...)`
- `AccountService.noConvertRepay(...)`
- `AccountService.oneClickRepay(...)`
- `AccountService.resetMmp(...)`
- `AccountService.setCollateralCoin(...)`
- `AccountService.setMarginMode(...)`
- `AccountService.setMmp(...)`
- `AccountService.setPriceLimit(...)`
- `AccountService.setSpotHedging(...)`
- `AccountService.upgradeToUtaPro(...)`
- `AffiliateService.getAffiliateSubList(...)`
- `AffiliateService.getAffiliateUserList(...)`
- `AssetService.cancelWithdrawal(...)`
- `AssetService.confirmConvertQuote(...)`
- `AssetService.createInternalTransfer(...)`
- `AssetService.createUniversalTransfer(...)`
- `AssetService.createWithdrawal(...)`
- `AssetService.getAllCoinsBalance(...)`
- `AssetService.getAssetInfo(...)`
- `AssetService.getCoinGreeks(...)`
- `AssetService.getCoinInfo(...)`
- `AssetService.getConvertResult(...)`
- `AssetService.getDeliveryRecord(...)`
- `AssetService.getDepositAddress(...)`
- `AssetService.getDepositRecords(...)`
- `AssetService.getExchangeCoinRecords(...)`
- `AssetService.getFundingDetail(...)`
- `AssetService.getInternalDepositRecords(...)`
- `AssetService.getInternalTransferRecords(...)`
- `AssetService.getSessionSettlement(...)`
- `AssetService.getSingleCoinBalance(...)`
- `AssetService.getSubDepositAddress(...)`
- `AssetService.getSubDepositRecords(...)`
- `AssetService.getSubUidList(...)`
- `AssetService.getTransferableCoin(...)`
- `AssetService.getUniversalTransferRecords(...)`
- `AssetService.getWithdrawRecords(...)`
- `AssetService.getWithdrawableAmount(...)`
- `AssetService.listConvertCoins(...)`
- `AssetService.listConvertHistory(...)`
- `AssetService.requestConvertQuote(...)`
- `BotService.closeComboBot(...)`
- `BotService.closeDcaBot(...)`
- `BotService.closeFuturesGridBot(...)`
- `BotService.closeFuturesMartingaleBot(...)`
- `BotService.closeGridBot(...)`
- `BotService.createComboBot(...)`
- `BotService.createDcaBot(...)`
- `BotService.createFuturesGridBot(...)`
- `BotService.createFuturesMartingaleBot(...)`
- `BotService.createGridBot(...)`
- `BotService.getComboDetail(...)`
- `BotService.getComboLimit(...)`
- `BotService.getFuturesGridDetail(...)`
- `BotService.getFuturesMartingaleDetail(...)`
- `BotService.getFuturesMartingaleLimit(...)`
- `BotService.getGridDetail(...)`
- `BotService.validateFuturesGridInput(...)`
- `BotService.validateGridInput(...)`
- `BrokerService.distributeAward(...)`
- `BrokerService.getAccountInfo(...)`
- `BrokerService.getAwardInfo(...)`
- `BrokerService.getCap(...)`
- `BrokerService.getDistributionRecord(...)`
- `BrokerService.getEarning(...)`
- `BrokerService.listAllUidDetails(...)`
- `BrokerService.setBrokerApiLimit(...)`
- `CryptoLoanService.adjustCollateral(...)`
- `CryptoLoanService.borrowFixed(...)`
- `CryptoLoanService.borrowFlexible(...)`
- `CryptoLoanService.calculateMaxBorrowableAmount(...)`
- `CryptoLoanService.cancelFixedBorrowOrder(...)`
- `CryptoLoanService.cancelFixedSupplyOrder(...)`
- `CryptoLoanService.getCollateralAdjustmentHistory(...)`
- `CryptoLoanService.getCollateralCurrencyData(...)`
- `CryptoLoanService.getFixedBorrowContractInfo(...)`
- `CryptoLoanService.getFixedBorrowOrderInfo(...)`
- `CryptoLoanService.getFixedBorrowOrderQuote(...)`
- `CryptoLoanService.getFixedRenewInfo(...)`
- `CryptoLoanService.getFixedRepaymentHistory(...)`
- `CryptoLoanService.getFixedSupplyContractInfo(...)`
- `CryptoLoanService.getFixedSupplyOrderInfo(...)`
- `CryptoLoanService.getFixedSupplyOrderQuote(...)`
- `CryptoLoanService.getFlexibleBorrowHistory(...)`
- `CryptoLoanService.getFlexibleOngoingCoin(...)`
- `CryptoLoanService.getFlexibleRepaymentHistory(...)`
- `CryptoLoanService.getLoanPosition(...)`
- `CryptoLoanService.getLoanableCurrencyData(...)`
- `CryptoLoanService.getMaxCollateralRedeemAmount(...)`
- `CryptoLoanService.renewFixed(...)`
- `CryptoLoanService.repayFixedCollateral(...)`
- `CryptoLoanService.repayFixedFull(...)`
- `CryptoLoanService.repayFlexible(...)`
- `CryptoLoanService.repayFlexibleCollateral(...)`
- `CryptoLoanService.supplyFixed(...)`
- `EarnService.addLiquidity(...)`
- `EarnService.addMargin(...)`
- `EarnService.claimLiquidityInterest(...)`
- `EarnService.getAdvanceEarnOrder(...)`
- `EarnService.getAdvanceEarnPosition(...)`
- `EarnService.getAdvanceEarnProduct(...)`
- `EarnService.getAdvanceEarnProductExtraInfo(...)`
- `EarnService.getDoubleWinLeverage(...)`
- `EarnService.getEarnAprHistory(...)`
- `EarnService.getEarnHourlyYieldHistory(...)`
- `EarnService.getEarnOrderHistory(...)`
- `EarnService.getEarnPosition(...)`
- `EarnService.getEarnProduct(...)`
- `EarnService.getEarnYieldHistory(...)`
- `EarnService.getFixedTermOrder(...)`
- `EarnService.getFixedTermPosition(...)`
- `EarnService.getFixedTermProduct(...)`
- `EarnService.getHoldToEarnProduct(...)`
- `EarnService.getHoldToEarnYieldHistory(...)`
- `EarnService.getLiquidityMiningLiquidationRecords(...)`
- `EarnService.getLiquidityMiningOrders(...)`
- `EarnService.getLiquidityMiningPositions(...)`
- `EarnService.getLiquidityMiningProducts(...)`
- `EarnService.getLiquidityMiningYieldRecords(...)`
- `EarnService.getRwaNavChart(...)`
- `EarnService.getRwaOrderList(...)`
- `EarnService.getRwaPositionList(...)`
- `EarnService.getRwaProductList(...)`
- `EarnService.getSmartLeverageRedeemEstAmountList(...)`
- `EarnService.getTokenDailyYield(...)`
- `EarnService.getTokenHistoricalApr(...)`
- `EarnService.getTokenHourlyYield(...)`
- `EarnService.getTokenOrderList(...)`
- `EarnService.getTokenPosition(...)`
- `EarnService.getTokenProduct(...)`
- `EarnService.listEarnCoupons(...)`
- `EarnService.modifyEarnPosition(...)`
- `EarnService.placeAdvanceEarnOrder(...)`
- `EarnService.placeEarnOrder(...)`
- `EarnService.placeFixedTermOrder(...)`
- `EarnService.placeRwaOrder(...)`
- `EarnService.placeTokenOrder(...)`
- `EarnService.pwmAssetTrend(...)`
- `EarnService.pwmClaim(...)`
- `EarnService.pwmCreateCustomPlan(...)`
- `EarnService.pwmFundNav(...)`
- `EarnService.pwmFundTransfer(...)`
- `EarnService.pwmGetNewPlanDetail(...)`
- `EarnService.pwmGetPlanDetail(...)`
- `EarnService.pwmInstCreateFund(...)`
- `EarnService.pwmInstCreateInvestmentPlan(...)`
- `EarnService.pwmInstCreateSubAccount(...)`
- `EarnService.pwmInstGetInvestmentPlans(...)`
- `EarnService.pwmInstListFunds(...)`
- `EarnService.pwmInstListOrders(...)`
- `EarnService.pwmInstManageInvestmentPlan(...)`
- `EarnService.pwmInstManageOrder(...)`
- `EarnService.pwmInstSettleProfit(...)`
- `EarnService.pwmInvestMore(...)`
- `EarnService.pwmListInvestmentPlans(...)`
- `EarnService.pwmListOrder(...)`
- `EarnService.pwmListProductCards(...)`
- `EarnService.pwmQueryFundTransferResult(...)`
- `EarnService.pwmRedeem(...)`
- `EarnService.pwmSubscribe(...)`
- `EarnService.redeemFixedTerm(...)`
- `EarnService.reinvestLiquidity(...)`
- `EarnService.removeLiquidity(...)`
- `EarnService.setFixedTermAutoInvest(...)`
- `MarketService.getAdlAlert(...)`
- `MarketService.getDeliveryPrice(...)`
- `MarketService.getFeeGroupInfo(...)`
- `MarketService.getFundingRateHistory(...)`
- `MarketService.getHistoricalVolatility(...)`
- `MarketService.getIndexPriceComponents(...)`
- `MarketService.getIndexPriceKline(...)`
- `MarketService.getInstrumentsInfo(...)`
- `MarketService.getInsurancePool(...)`
- `MarketService.getLongShortRatio(...)`
- `MarketService.getMarkPriceKline(...)`
- `MarketService.getMarketKline(...)`
- `MarketService.getNewDeliveryPrice(...)`
- `MarketService.getOpenInterest(...)`
- `MarketService.getOrderPriceLimit(...)`
- `MarketService.getOrderbook(...)`
- `MarketService.getPremiumIndexPriceKline(...)`
- `MarketService.getRecentPublicTrades(...)`
- `MarketService.getRiskLimit(...)`
- `MarketService.getRpiOrderbook(...)`
- `MarketService.getServerTime(...)`
- `MarketService.getTickers(...)`
- `P2pService.getAccountInfo(...)`
- `P2pService.getAds(...)`
- `P2pService.getAllOrders(...)`
- `P2pService.getChatMessages(...)`
- `P2pService.getCounterpartyUserInfo(...)`
- `P2pService.getMyAdDetails(...)`
- `P2pService.getMyAds(...)`
- `P2pService.getOrderDetail(...)`
- `P2pService.getPendingOrders(...)`
- `P2pService.getUserPayment(...)`
- `P2pService.markOrderAsPaid(...)`
- `P2pService.postAd(...)`
- `P2pService.releaseAssets(...)`
- `P2pService.removeAd(...)`
- `P2pService.sendChatMessage(...)`
- `P2pService.updateAd(...)`
- `P2pService.uploadChatFile(...)`
- `PositionService.addReduceMargin(...)`
- `PositionService.confirmNewRiskLimit(...)`
- `PositionService.getClosePosition(...)`
- `PositionService.getClosedPnl(...)`
- `PositionService.getMovePositionHistory(...)`
- `PositionService.getPositionInfo(...)`
- `PositionService.movePosition(...)`
- `PositionService.setAutoAddMargin(...)`
- `PositionService.setLeverage(...)`
- `PositionService.setTradingStop(...)`
- `PositionService.switchPositionMode(...)`
- `RfqService.acceptNonLpQuote(...)`
- `RfqService.cancelAllQuotes(...)`
- `RfqService.cancelAllRfqs(...)`
- `RfqService.cancelQuote(...)`
- `RfqService.cancelRfq(...)`
- `RfqService.createQuote(...)`
- `RfqService.createRfq(...)`
- `RfqService.executeQuote(...)`
- `RfqService.getPublicTrades(...)`
- `RfqService.getQuotes(...)`
- `RfqService.getQuotesRealtime(...)`
- `RfqService.getRfqConfig(...)`
- `RfqService.getRfqs(...)`
- `RfqService.getRfqsRealtime(...)`
- `RfqService.getTradeHistory(...)`
- `SpotMarginService.getHistoricalInterestRate(...)`
- `SpotMarginService.getPositionTiers(...)`
- `SpotMarginService.getTieredCollateralRatio(...)`
- `SpotMarginService.getVipMarginData(...)`
- `TradeService.amendOrder(...)`
- `TradeService.batchAmendOrders(...)`
- `TradeService.batchCancelOrders(...)`
- `TradeService.batchCreateOrders(...)`
- `TradeService.cancelAllOrders(...)`
- `TradeService.cancelOrder(...)`
- `TradeService.createOrder(...)`
- `TradeService.getOpenOrders(...)`
- `TradeService.getOrderHistory(...)`
- `TradeService.getSpotBorrowQuota(...)`
- `TradeService.getTradeHistory(...)`
- `TradeService.getTradeHistoryAllTime(...)`
- `TradeService.preCheckOrder(...)`
- `TradeService.setDcpTimeWindow(...)`
- `UserService.createSubApiKey(...)`
- `UserService.createSubMember(...)`
- `UserService.deleteApiKey(...)`
- `UserService.deleteSubApiKey(...)`
- `UserService.deleteSubMember(...)`
- `UserService.freezeSubMember(...)`
- `UserService.getAffiliateCustomOpenInfo(...)`
- `UserService.getApiKey(...)`
- `UserService.getMemberAccountType(...)`
- `UserService.listEscrowSubMembers(...)`
- `UserService.listReferrals(...)`
- `UserService.listSubApiKeys(...)`
- `UserService.listSubMembers(...)`
- `UserService.listSubMembersPaginated(...)`
- `UserService.signAgreement(...)`
- `UserService.updateApiKey(...)`
- `UserService.updateSubApiKey(...)`

### Notes

- Typed response DTOs ship for the highest-hit endpoints in `MarketService`,
  `TradeService`, `AccountService`, and `PositionService` this release
  (`Ticker`, `TickersResult`, `KlineResult`, `OrderbookResult`, `ServerTimeResult`,
  `CreateOrderResult`, `AmendOrderResult`, `CancelOrderResult`, `OpenOrdersResult`,
  `OrderHistoryResult`, `TradeHistoryResult`, `BatchCreateOrdersResult`,
  `BatchAmendOrdersResult`, `BatchCancelOrdersResult`, `CancelAllOrdersResult`,
  `PreCheckOrderResult`, `SpotBorrowQuotaResult`, `WalletBalanceResult`,
  `PositionInfoResult`). Other endpoints still return `ApiResponse<unknown>`
  and will get typed responses in follow-up releases.
- `EarnService.*` and `PWM*` bodies use hand-written `interface` types for their
  nested `Record<string, unknown>` fields, so key names are checked at compile
  time even where individual values are still `unknown`.
- `BotService` methods (`createGridBot`, `createFuturesGridBot`, `createComboBot`,
  `createFuturesMartingaleBot`, `createDcaBot`, and their `close*` / `get*` /
  `validate*` peers) accept `camelCase` params on the call site and translate
  to `snake_case` on the wire. `createDcaBot.parameters` is a passthrough object
  and must use the keys from the Bybit docs verbatim.
