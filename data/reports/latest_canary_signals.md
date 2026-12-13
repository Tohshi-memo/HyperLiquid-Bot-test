# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T11:52:34.227075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `71.57` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_index_leads_crypto: score `1.3444` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `-0.0112` n `240`; crypto_major avg `-0.0235` n `8`; equity avg `0.072` n `169`; fx avg `0.003` n `6`; index avg `0.0014` n `27`; metal avg `0.0115` n `21`; unknown avg `1.5964` n `1266`
- 1h: commodity avg `-0.0028` n `13`; crypto_alt avg `-0.0514` n `240`; crypto_major avg `0.0721` n `8`; equity avg `-0.0972` n `169`; fx avg `0.0077` n `6`; index avg `-0.0016` n `27`; metal avg `0.0112` n `21`; unknown avg `0.4986` n `1246`
- 4h: commodity avg `-0.0057` n `13`; crypto_alt avg `-0.5971` n `240`; crypto_major avg `-1.3724` n `8`; equity avg `-0.4335` n `169`; fx avg `0.0014` n `6`; index avg `-0.028` n `27`; metal avg `0.0023` n `21`; unknown avg `2.1784` n `1210`
- 24h: commodity avg `0.0762` n `13`; crypto_alt avg `0.6162` n `240`; crypto_major avg `0.2778` n `8`; equity avg `0.1901` n `169`; fx avg `0.0179` n `6`; index avg `0.0131` n `27`; metal avg `0.0394` n `21`; unknown avg `112.1111` n `1103`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1506`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1504`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
