# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T03:37:27.114961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.9716` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.9493` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.407` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `-0.1` n `240`; crypto_major avg `0.2301` n `8`; equity avg `0.0042` n `169`; fx avg `-0.0051` n `6`; index avg `0.0015` n `27`; metal avg `-0.0084` n `21`; unknown avg `18.8995` n `1271`
- 1h: commodity avg `0.024` n `13`; crypto_alt avg `0.6732` n `240`; crypto_major avg `1.3108` n `8`; equity avg `0.2441` n `169`; fx avg `0.0004` n `6`; index avg `0.0302` n `27`; metal avg `0.022` n `21`; unknown avg `0.8297` n `1261`
- 4h: commodity avg `0.063` n `13`; crypto_alt avg `1.8608` n `240`; crypto_major avg `4.0123` n `8`; equity avg `0.6053` n `169`; fx avg `0.0063` n `6`; index avg `-0.0002` n `27`; metal avg `0.0407` n `21`; unknown avg `2.5299` n `1235`
- 24h: commodity avg `0.0663` n `13`; crypto_alt avg `1.2826` n `240`; crypto_major avg `1.9181` n `8`; equity avg `-0.0075` n `169`; fx avg `0.0162` n `6`; index avg `-0.0874` n `27`; metal avg `-0.0636` n `21`; unknown avg `251.5682` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
