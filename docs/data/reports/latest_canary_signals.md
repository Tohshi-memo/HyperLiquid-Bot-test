# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T09:22:27.165372+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0251` n `13`; crypto_alt avg `0.2012` n `240`; crypto_major avg `0.1796` n `8`; equity avg `0.0012` n `206`; fx avg `0.0033` n `6`; index avg `0.0009` n `27`; metal avg `0.0021` n `21`; unknown avg `0.1777` n `1369`
- 1h: commodity avg `-0.0135` n `13`; crypto_alt avg `0.4328` n `240`; crypto_major avg `0.2265` n `8`; equity avg `-0.0385` n `206`; fx avg `0.0089` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0059` n `21`; unknown avg `1.3576` n `1351`
- 4h: commodity avg `-0.0073` n `13`; crypto_alt avg `0.8618` n `240`; crypto_major avg `0.728` n `8`; equity avg `0.0776` n `206`; fx avg `0.0166` n `6`; index avg `0.0088` n `27`; metal avg `0.0153` n `21`; unknown avg `4.0404` n `1283`
- 24h: commodity avg `-0.0586` n `13`; crypto_alt avg `0.2886` n `240`; crypto_major avg `0.6704` n `8`; equity avg `0.4497` n `203`; fx avg `-0.0119` n `6`; index avg `0.0061` n `27`; metal avg `0.0492` n `21`; unknown avg `155.0413` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
