# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T01:37:28.554766+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.0837` n `240`; crypto_major avg `0.0746` n `8`; equity avg `0.0119` n `170`; fx avg `-0.0005` n `6`; index avg `0.005` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.2255` n `1286`
- 1h: commodity avg `0.0043` n `13`; crypto_alt avg `-0.4017` n `240`; crypto_major avg `-0.0213` n `8`; equity avg `-0.0143` n `170`; fx avg `-0.0014` n `6`; index avg `0.0003` n `27`; metal avg `-0.0048` n `21`; unknown avg `0.2631` n `1264`
- 4h: commodity avg `0.0171` n `13`; crypto_alt avg `0.0786` n `240`; crypto_major avg `-0.0727` n `8`; equity avg `-0.0571` n `170`; fx avg `-0.0021` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0091` n `21`; unknown avg `-0.14` n `1230`
- 24h: commodity avg `-0.0432` n `13`; crypto_alt avg `0.2673` n `240`; crypto_major avg `0.3587` n `8`; equity avg `-0.0835` n `170`; fx avg `0.0014` n `6`; index avg `0.0057` n `27`; metal avg `-0.0108` n `21`; unknown avg `4.96` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
