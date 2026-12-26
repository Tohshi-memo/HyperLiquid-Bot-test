# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T17:52:32.550951+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.0229` n `240`; crypto_major avg `0.0126` n `8`; equity avg `-0.0626` n `206`; fx avg `-0.002` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0083` n `21`; unknown avg `0.0254` n `1369`
- 1h: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.052` n `240`; crypto_major avg `-0.0031` n `8`; equity avg `-0.0183` n `206`; fx avg `0.0016` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0082` n `21`; unknown avg `-0.7852` n `1345`
- 4h: commodity avg `0.0159` n `13`; crypto_alt avg `-0.307` n `240`; crypto_major avg `-0.0563` n `8`; equity avg `0.0547` n `203`; fx avg `0.0076` n `6`; index avg `-0.0125` n `27`; metal avg `-0.0038` n `21`; unknown avg `-0.134` n `1325`
- 24h: commodity avg `-0.1551` n `13`; crypto_alt avg `-0.0522` n `240`; crypto_major avg `-0.1037` n `8`; equity avg `-0.0892` n `203`; fx avg `0.0528` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0239` n `21`; unknown avg `108.8332` n `1031`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
