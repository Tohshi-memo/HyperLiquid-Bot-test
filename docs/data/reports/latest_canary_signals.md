# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T01:22:28.573738+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `0.4578` n `240`; crypto_major avg `0.9341` n `8`; equity avg `0.2407` n `169`; fx avg `0.0005` n `6`; index avg `0.0245` n `27`; metal avg `0.0046` n `21`; unknown avg `0.3213` n `1269`
- 1h: commodity avg `-0.0023` n `13`; crypto_alt avg `0.2418` n `240`; crypto_major avg `0.8937` n `8`; equity avg `0.3753` n `169`; fx avg `0.0053` n `6`; index avg `0.0572` n `27`; metal avg `-0.0006` n `21`; unknown avg `19.2965` n `1257`
- 4h: commodity avg `0.016` n `13`; crypto_alt avg `0.8026` n `240`; crypto_major avg `0.5694` n `8`; equity avg `0.2539` n `169`; fx avg `-0.0523` n `6`; index avg `-0.0821` n `27`; metal avg `-0.0216` n `21`; unknown avg `344.3395` n `1225`
- 24h: commodity avg `0.0273` n `13`; crypto_alt avg `1.8358` n `240`; crypto_major avg `-0.3012` n `8`; equity avg `0.9251` n `169`; fx avg `0.0447` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0094` n `21`; unknown avg `249.8127` n `1048`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
