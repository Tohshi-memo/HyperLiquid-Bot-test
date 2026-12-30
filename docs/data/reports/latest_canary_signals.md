# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T13:37:33.516565+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `0.0802` n `240`; crypto_major avg `0.057` n `8`; equity avg `-0.0315` n `206`; fx avg `0.0123` n `6`; index avg `-0.0036` n `27`; metal avg `0.1369` n `21`; unknown avg `5.4984` n `1502`
- 1h: commodity avg `-0.0778` n `13`; crypto_alt avg `0.109` n `240`; crypto_major avg `-0.0432` n `8`; equity avg `0.0218` n `206`; fx avg `0.0052` n `6`; index avg `-0.0044` n `27`; metal avg `0.1419` n `21`; unknown avg `5.8281` n `1478`
- 4h: commodity avg `0.0776` n `13`; crypto_alt avg `0.3874` n `240`; crypto_major avg `0.1866` n `8`; equity avg `0.2514` n `206`; fx avg `0.0072` n `6`; index avg `0.0386` n `27`; metal avg `-0.1074` n `21`; unknown avg `1.5778` n `1460`
- 24h: commodity avg `-0.6475` n `13`; crypto_alt avg `1.7326` n `240`; crypto_major avg `0.2456` n `8`; equity avg `-0.6392` n `206`; fx avg `-0.1833` n `6`; index avg `-0.0155` n `27`; metal avg `-0.6052` n `21`; unknown avg `1.056` n `1072`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
