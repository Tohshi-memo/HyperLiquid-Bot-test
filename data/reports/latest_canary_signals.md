# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T23:37:29.274253+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0998` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `0.1224` n `240`; crypto_major avg `0.1089` n `8`; equity avg `0.1844` n `168`; fx avg `-0.0103` n `6`; index avg `0.0122` n `27`; metal avg `-0.0332` n `21`; unknown avg `3.9402` n `1266`
- 1h: commodity avg `-0.0363` n `13`; crypto_alt avg `0.0185` n `240`; crypto_major avg `0.1161` n `8`; equity avg `0.3244` n `168`; fx avg `-0.0051` n `6`; index avg `0.0243` n `27`; metal avg `-0.0145` n `21`; unknown avg `163.8225` n `1238`
- 4h: commodity avg `-0.0023` n `13`; crypto_alt avg `-1.1883` n `240`; crypto_major avg `-1.1182` n `8`; equity avg `-0.8685` n `168`; fx avg `-0.0001` n `6`; index avg `-0.0184` n `27`; metal avg `-0.0992` n `21`; unknown avg `5.9032` n `1196`
- 24h: commodity avg `1.2099` n `13`; crypto_alt avg `0.1149` n `240`; crypto_major avg `-0.0476` n `8`; equity avg `1.6448` n `168`; fx avg `0.0852` n `6`; index avg `0.1806` n `27`; metal avg `-0.0244` n `21`; unknown avg `2.1599` n `1072`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
