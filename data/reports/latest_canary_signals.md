# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T22:07:27.911743+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0234` n `13`; crypto_alt avg `-0.1332` n `240`; crypto_major avg `-0.2713` n `8`; equity avg `-0.0689` n `169`; fx avg `0.0021` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.1638` n `1251`
- 1h: commodity avg `0.0022` n `13`; crypto_alt avg `-0.4174` n `240`; crypto_major avg `-0.5021` n `8`; equity avg `-0.0603` n `169`; fx avg `0.01` n `6`; index avg `0.0078` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.0768` n `1241`
- 4h: commodity avg `0.0436` n `13`; crypto_alt avg `-0.2609` n `240`; crypto_major avg `-0.2427` n `8`; equity avg `-0.0382` n `169`; fx avg `0.0269` n `6`; index avg `0.0071` n `27`; metal avg `-0.0178` n `21`; unknown avg `0.1037` n `1201`
- 24h: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.171` n `240`; crypto_major avg `0.3844` n `8`; equity avg `0.1236` n `169`; fx avg `0.0216` n `6`; index avg `0.0255` n `27`; metal avg `0.0019` n `21`; unknown avg `1.1719` n `1076`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.145`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
