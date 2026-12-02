# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T01:52:30.839424+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0045` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0224` n `13`; crypto_alt avg `0.019` n `240`; crypto_major avg `-0.0162` n `8`; equity avg `0.2189` n `168`; fx avg `-0.0095` n `6`; index avg `0.0318` n `27`; metal avg `-0.0918` n `21`; unknown avg `7.1729` n `1266`
- 1h: commodity avg `0.0835` n `13`; crypto_alt avg `-0.1853` n `240`; crypto_major avg `-0.0837` n `8`; equity avg `-0.0628` n `168`; fx avg `-0.0129` n `6`; index avg `-0.0122` n `27`; metal avg `-0.0874` n `21`; unknown avg `9.0584` n `1260`
- 4h: commodity avg `0.0581` n `13`; crypto_alt avg `-1.0464` n `240`; crypto_major avg `-0.9337` n `8`; equity avg `-0.112` n `168`; fx avg `-0.0236` n `6`; index avg `0.0708` n `27`; metal avg `-0.2748` n `21`; unknown avg `0.4964` n `1224`
- 24h: commodity avg `1.3655` n `13`; crypto_alt avg `0.0736` n `240`; crypto_major avg `0.351` n `8`; equity avg `2.1093` n `168`; fx avg `0.0416` n `6`; index avg `0.2578` n `27`; metal avg `-0.0332` n `21`; unknown avg `5.7634` n `1102`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0504`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.049`, n `668`, weak_sample_signal
