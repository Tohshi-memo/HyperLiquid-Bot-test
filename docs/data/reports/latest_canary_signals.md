# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T14:22:35.417022+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0837` n `13`; crypto_alt avg `0.2466` n `240`; crypto_major avg `0.3964` n `8`; equity avg `-0.0268` n `206`; fx avg `-0.0114` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0525` n `21`; unknown avg `1.3496` n `1510`
- 1h: commodity avg `0.0274` n `13`; crypto_alt avg `0.4593` n `240`; crypto_major avg `0.6692` n `8`; equity avg `0.0188` n `206`; fx avg `0.0108` n `6`; index avg `-0.0066` n `27`; metal avg `0.2429` n `21`; unknown avg `2.2702` n `1482`
- 4h: commodity avg `0.1868` n `13`; crypto_alt avg `0.7527` n `240`; crypto_major avg `0.776` n `8`; equity avg `0.3855` n `206`; fx avg `0.0006` n `6`; index avg `0.0407` n `27`; metal avg `0.0333` n `21`; unknown avg `1.9526` n `1464`
- 24h: commodity avg `-0.6866` n `13`; crypto_alt avg `2.4594` n `240`; crypto_major avg `0.9339` n `8`; equity avg `-0.6256` n `206`; fx avg `-0.2133` n `6`; index avg `-0.021` n `27`; metal avg `-0.4942` n `21`; unknown avg `1.4867` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1576`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
