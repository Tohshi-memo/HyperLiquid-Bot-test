# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T05:37:27.489068+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0507` n `13`; crypto_alt avg `0.1271` n `240`; crypto_major avg `0.0452` n `8`; equity avg `0.2014` n `168`; fx avg `0.0152` n `6`; index avg `0.0269` n `27`; metal avg `-0.0136` n `21`; unknown avg `159.8153` n `1262`
- 1h: commodity avg `0.0837` n `13`; crypto_alt avg `-0.0964` n `240`; crypto_major avg `-0.1184` n `8`; equity avg `-0.049` n `168`; fx avg `-0.0101` n `6`; index avg `0.0021` n `27`; metal avg `0.0561` n `21`; unknown avg `2.5311` n `1254`
- 4h: commodity avg `0.1018` n `13`; crypto_alt avg `0.5505` n `240`; crypto_major avg `0.5632` n `8`; equity avg `-0.8621` n `168`; fx avg `-0.0204` n `6`; index avg `-0.1106` n `27`; metal avg `0.2908` n `21`; unknown avg `7.111` n `1242`
- 24h: commodity avg `1.107` n `13`; crypto_alt avg `-0.8015` n `240`; crypto_major avg `-0.7816` n `8`; equity avg `0.7094` n `168`; fx avg `0.0284` n `6`; index avg `0.0758` n `27`; metal avg `0.0396` n `21`; unknown avg `1.3865` n `1106`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0542`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.046`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0434`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0391`, n `668`, weak_sample_signal
