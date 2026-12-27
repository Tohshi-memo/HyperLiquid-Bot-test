# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T01:37:32.164178+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.0271` n `240`; crypto_major avg `-0.0951` n `8`; equity avg `-0.0361` n `206`; fx avg `-0.0046` n `6`; index avg `-0.0009` n `27`; metal avg `0.0005` n `21`; unknown avg `-0.2328` n `1369`
- 1h: commodity avg `-0.0187` n `13`; crypto_alt avg `-0.186` n `240`; crypto_major avg `-0.1804` n `8`; equity avg `-0.0575` n `206`; fx avg `-0.0031` n `6`; index avg `0.0005` n `27`; metal avg `0.0041` n `21`; unknown avg `0.4032` n `1345`
- 4h: commodity avg `-0.0452` n `13`; crypto_alt avg `0.0897` n `240`; crypto_major avg `0.0635` n `8`; equity avg `0.0732` n `206`; fx avg `-0.0208` n `6`; index avg `0.0043` n `27`; metal avg `0.0038` n `21`; unknown avg `0.0619` n `1317`
- 24h: commodity avg `-0.1015` n `13`; crypto_alt avg `-1.828` n `240`; crypto_major avg `-1.5288` n `8`; equity avg `0.2649` n `203`; fx avg `-0.0136` n `6`; index avg `-0.0081` n `27`; metal avg `0.0194` n `21`; unknown avg `102.1121` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
